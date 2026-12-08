# Klaster RabbitMQ na trzech serwerach Ubuntu w AWS

Projekt zawiera środowisko trzech maszyn wirtualnych Ubuntu 24.04 LTS w chmurze AWS oraz playbooki Ansible, które instalują na nich RabbitMQ, łączą go w klaster, aktualizują pakiety i raportują stan serwerów do jednej tabeli.

## Struktura projektu

```
ansible.cfg                    konfiguracja Ansible
inventory.yml                  grupa maszyny-ubuntu z trzema serwerami
keys/                          klucze SSH 
01_playbook_instalacyjny.yml   instalacja RabbitMQ, klaster, użytkownik admin
02_aktualizacja_pakietow.yml   aktualizacja pakietów i zapis daty aktualizacji na serwerach
03_stan_serwerow.yml           tabela ze stanem serwerów (stan_serwerow.md)
stan_serwerow.md               tabela ze stanem serwerów (tworzy ją playbook 03)
```

# Środowisko AWS 3 serwery Ubuntu

## Cel

Uruchomienie trzech maszyn wirtualnych Ubuntu 24.04 LTS w jednej sieci AWS VPC. Każda maszyna ma publiczny adres IPv4 do połączeń SSH z komputera administratora oraz prywatny adres IPv4 do komunikacji wewnątrz VPC.

## Architektura i sieć

| Element | Wartość |
|---|---|
| Region AWS | `eu-north-1` (Europe - Stockholm) |
| VPC | `vpc-0b9a4452d9800d87a` (Sieć-vpc) |
| CIDR VPC | `10.0.0.0/16` |
| Publiczna podsieć | `subnet-072896c7d7f9a4db0` (Sieć-public-subnet) |
| CIDR publicznej podsieci | `10.0.1.0/24` |
| Internet Gateway | `igw-0c5034b7225ce738b` |
| Publiczna tablica routingu | `rtb-03fba84ac498ba861` (Sieć-public-rtb) |
| Security Group | `sg-0d60812edc24677ec` (ubuntu-security) |

### Routing

Publiczna tablica routingu zawiera:

| Destination | Target |
|---|---|
| `10.0.0.0/16` | `local` |
| `0.0.0.0/0` | `igw-0c5034b7225ce738b` |

**Ważne:** Publiczna podsieć `subnet-072896c7d7f9a4db0` musi być jawnie przypisana do `Sieć-public-rtb`. 

Prywatna podsieć powinna pozostać przypisana do prywatnej tablicy routingu.

W ustawieniach publicznej podsieci należy włączyć **Auto-assign public IPv4 address**.

## Specyfikacja maszyn

Wszystkie trzy instancje zostały uruchomione w regionie `eu-north-1`, w strefie dostępności `eu-north-1a`. Nazwy hostów w Ansible i w systemie to `Ubuntu-serwer-1`, `Ubuntu-serwer-2` i `Ubuntu-serwer-3`.

| Nazwa | Instance ID | System | Typ | RAM | Publiczny IPv4 |
|---|---|---|---|---|---|
| Ubuntu Serwer 1 | `i-0bcfaab0204af4067` | Ubuntu Server 24.04 LTS | t3.micro | 1 GiB | `(publiczne_ip_serwera_1)` |
| Ubuntu Serwer 2 | `i-08636b8b019b2f1dc` | Ubuntu Server 24.04 LTS | t3.micro | 1 GiB | `(publiczne_ip_serwera_2)` |
| Ubuntu Serwer 3 | `i-07fa981db687c1dd0` | Ubuntu Server 24.04 LTS | t3.micro | 1 GiB | `(publiczne_ip_serwera_3)` |

Adresy prywatne są nadawane automatycznie z podsieci `10.0.1.0/24` i służą maszynom do komunikacji między sobą (w tym do klastra RabbitMQ). Nie trzeba ich nigdzie wpisywać, bo Ansible pobiera je sam z faktów o maszynie. Adres prywatny danej maszyny można sprawdzić poleceniem `hostname -I`.

## Security Group  ubuntu-security

Ta sama Security Group powinna być przypisana do wszystkich trzech instancji.

### Reguły przychodzące (Inbound)

| Typ | Protokół / port | Źródło | Przeznaczenie |
|---|---|---|---|
| SSH | TCP / 22 | `(ip_administratora_sieci)/32` | SSH z komputera administratora |
| SSH | TCP / 22 | `sg-0d60812edc24677ec` | SSH pomiędzy instancjami |
| All ICMP - IPv4 | ICMP / All | `sg-0d60812edc24677ec` | Ping pomiędzy instancjami |
| Custom TCP | TCP / 4369 | `sg-0d60812edc24677ec` | RabbitMQ: epmd (wykrywanie węzłów) |
| Custom TCP | TCP / 25672 | `sg-0d60812edc24677ec` | RabbitMQ: komunikacja między węzłami |
| Custom TCP | TCP / 35672-35682 | `sg-0d60812edc24677ec` | RabbitMQ: narzędzia CLI |
| Custom TCP | TCP / 5672 | `sg-0d60812edc24677ec` | RabbitMQ: AMQP (klienci) |

**Adres `(ip_administratora_sieci)/32` musi być aktualnym publicznym adresem IP komputera administratora.** Jeśli adres się zmieni, należy zaktualizować regułę SSH.

Bez reguł dla portów 4369 i 25672 węzły RabbitMQ nie połączą się w klaster. Panel zarządzania (port 15672) nie jest otwarty w Security Group, dostęp do niego opisano w sekcji o panelu RabbitMQ.

### Reguły wychodzące (Outbound)

| Typ | Protokół / port | Cel |
|---|---|---|
| All traffic | All | `0.0.0.0/0` |

Nie powinno się otwierać SSH dla całego Internetu (`0.0.0.0/0`). Dostęp administracyjny powinien być ograniczony do zaufanego adresu IP.

## Tworzenie instancji EC2

Dla każdej z trzech maszyn zastosowano następujące ustawienia:

1. Otworzyć **EC2 -> Instances -> Launch instances**.
2. Wybrać obraz Ubuntu Server 24.04 LTS, architektura 64-bit x86 (AMD64).
3. Wybrać typ instancji t3.micro (2 vCPU, 1 GiB RAM).
4. Wybrać parę kluczy SSH. W środowisku używany jest klucz `Krzysztof-key.pem` (plik prywatny `.pem` należy bezpiecznie przechowywać).
5. W ustawieniach sieci wybrać VPC `vpc-0b9a4452d9800d87a` i publiczną podsieć `subnet-072896c7d7f9a4db0`.
6. Ustawić **Auto-assign public IP: Enable**.
7. Przypisać Security Group `ubuntu-security`.
8. Uruchomić instancję i zaczekać na status **3/3 checks passed**.

## Połączenie SSH z komputera administratora

Na komputerze z Ubuntu, w katalogu zawierającym plik klucza:

```bash
chmod 400 Krzysztof-key.pem
```

Połączenie z poszczególnymi serwerami:

```bash
ssh -i Krzysztof-key.pem ubuntu@{ip_maszyny}
```
Domyślny użytkownik dla oficjalnego obrazu Ubuntu na EC2 to `ubuntu`.

# Playbooki Ansible

## Przed uruchomieniem playbooków

Jeśli maszyny wirtualne nie są uruchomione, trzeba je włączyć w konsoli AWS.
Po każdym uruchomieniu maszyny należy upewnić się, że **adresy publiczne zgadzają się z adresami w pliku `inventory.yml`**. Bez Elastic IP AWS przydziela nowy publiczny adres po każdym zatrzymaniu i ponownym uruchomieniu instancji. Aktualny adres jest widoczny w kolumnie **Public IPv4 address**. Jeśli któryś adres się różni, należy poprawić go w pliku `inventory.yml`, w polu `ansible_host` odpowiedniego serwera:

```
Ubuntu-serwer-1:
  ansible_host: <aktualny_publiczny_adres>
```

Poprawność adresów i połączenia SSH sprawdzamy poleceniem:

```bash
ansible -i inventory.yml maszyny-ubuntu -m ping
```

Każdy serwer powinien odpowiedzieć `SUCCESS` i `pong`. Dopiero wtedy uruchamiamy playbooki. Po zmianie adresów warto też zaktualizować tabelę ze specyfikacją maszyn i polecenia SSH w tym pliku.

## 01_playbook_instalacyjny.yml

Jednorazowy playbook, który instaluje RabbitMQ na trzech serwerach, łączy je w klaster i tworzy użytkownika administracyjnego. Jest idempotentny: przy ponownym uruchomieniu to, co już jest zainstalowane i działa, zostaje pominięte.

```bash
ansible-playbook -i inventory.yml 01_playbook_instalacyjny.yml
```

**Wymagania.** Nazwa hosta ustawiona na każdej maszynie musi być identyczna z nazwą w `inventory.yml` (np. `Ubuntu-serwer-1`), ponieważ nazwa węzła RabbitMQ (`rabbit@Ubuntu-serwer-1`) rozróżnia wielkość liter. Wszystkie maszyny muszą mieć tę samą wersję Ubuntu i RabbitMQ (obecnie 3.12.1 na Erlangu 25.3). Security Group musi przepuszczać ruch między maszynami na portach opisanych wyżej.

### Część 1: instalacja i konfiguracja

Dotyczy grupy `maszyny-ubuntu` i wykonuje po kolei:

**Instalacja pakietów** apt: `curl`, `vim` i `rabbitmq-server` ze `state: present`, więc zainstalowane pakiety są pomijane.

**Wpisy w `/etc/hosts`** (`blockinfile`): blok z prywatnym adresem i nazwą każdego węzła. Adres jest pobierany z faktów `ansible_default_ipv4.address`, więc nie trzeba go wpisywać w inventory. Dzięki temu każdy węzeł rozwiązuje nazwy pozostałych, a RabbitMQ łączy się właśnie po nazwach.

**Plugin management**: `rabbitmq-plugins enable --offline rabbitmq_management`. Zadanie jest `changed` tylko wtedy, gdy plugin faktycznie został włączony, i wywołuje restart RabbitMQ.

**Erlang cookie**: plik `/var/lib/rabbitmq/.erlang.cookie` (właściciel `rabbitmq`, uprawnienia `0400`) z identyczną treścią na wszystkich węzłach. Cookie to współdzielony sekret, węzły łączą się ze sobą tylko wtedy, gdy mają takie samo. Po pierwszym uruchomieniu **nie wolno zmieniać cookie**, bo zmiana rozłącza działający klaster.

**Usługa**: `rabbitmq-server` jest uruchomiony i włączony przy starcie systemu.

**Handler `Restart rabbitmq`**: restartuje RabbitMQ tylko wtedy, gdy zmienił się plugin lub cookie. Handlery wykonują się na końcu, czyli przed łączeniem w klaster. Przy pierwszym uruchomieniu restart następuje raz.

### Część 2: łączenie w klaster

Dotyczy serwerów 2 i 3 (`hosts: maszyny-ubuntu:!Ubuntu-serwer-1`, wykrzyknik oznacza wykluczenie). Serwer 1 jest punktem odniesienia (`seed_node: rabbit@Ubuntu-serwer-1`), pozostałe dołączają do niego.

**Sprawdzenie** (`rabbitmqctl cluster_status`): czy węzeł jest już w klastrze.

**Dołączenie** (`shell` z `set -e`): kolejno `stop_app`, `reset`, `join_cluster` i `start_app`. Zadanie wykonuje się tylko wtedy, gdy `seed_node` nie występuje w wyniku `cluster_status`. Dzięki `set -e` błąd któregokolwiek polecenia przerywa zadanie i jest widoczny w wyniku. Polecenie `reset` kasuje dane węzła, co na świeżej instalacji nie ma znaczenia.

Poprawność klastra można sprawdzić w dowolnym momencie:

```bash
ansible -i inventory.yml Ubuntu-serwer-1 -b -a "rabbitmqctl cluster_status"
```

Poprawny klaster pokazuje wszystkie trzy węzły w sekcjach `Disk Nodes` i `Running Nodes`, a sekcje `Alarms` i `Network Partitions` są puste.

### Część 3: użytkownik admin

Dotyczy serwera 1 (użytkownicy RabbitMQ replikują się w klastrze, więc wystarczy utworzyć go raz). Domyślny użytkownik `guest` działa tylko z `localhost`, dlatego do panelu z przeglądarki i do aplikacji potrzebny jest własny użytkownik.

**Utworzenie użytkownika** `admin`: `add_user`, `set_user_tags admin administrator` i `set_permissions -p / admin ".*" ".*" ".*"`. Zadanie ma `set -e` i `no_log`, a wykonuje się tylko wtedy, gdy użytkownik `admin` jeszcze nie istnieje. Hasło pochodzi ze zmiennej `rabbitmq_admin_password`. Jeśli chcielibyśmy zmienić hasło piszemy:

```bash
rabbitmqctl change_password admin <nowe_hasło>
```

## 02_aktualizacja_pakietow.yml

Playbook aktualizuje pakiety na serwerach, w razie potrzeby restartuje serwer, sprawdza, czy RabbitMQ działa po aktualizacji, i zapisuje datę aktualizacji do pliku tekstowego na serwerze. Plik jest później odczytywany przez playbook `03_stan_serwerow.yml`.

```bash
ansible-playbook -i inventory.yml 02_aktualizacja_pakietow.yml
```

Serwery są aktualizowane **po jednym** (`serial: 1`), a błąd na którymkolwiek z nich zatrzymuje aktualizację kolejnych (`any_errors_fatal: true`). Dzięki temu aktualizacja pakietów RabbitMQ lub Erlanga nie wyłączy jednocześnie wszystkich węzłów klastra.

Dla każdego serwera playbook wykonuje po kolei:

**Aktualizacja pakietów** (`apt`): `update_cache` i `upgrade: safe`, czyli inaczej `apt-get upgrade`, który niczego nie usuwa.

**Restart serwera**: jeśli po aktualizacji system wymaga restartu (istnieje plik `/var/run/reboot-required`, np. po zmianie jądra), playbook automatycznie restartuje serwer i czeka, aż ponownie będzie dostępny po SSH. Dzięki `serial: 1` restartowany jest zawsze tylko jeden serwer naraz.

**Sprawdzenie RabbitMQ**: usługa `rabbitmq-server` musi być w stanie `active`. Playbook czeka na to do 60 sekund, ponieważ aktualizacja lub restart zatrzymuje RabbitMQ na czas uruchamiania. Jeśli usługa nie wstanie, aktualizacja kolejnych serwerów jest przerywana.

**Zapis daty**: na każdym serwerze powstaje plik `/var/log/ostatnia_aktualizacja.txt` z datą i godziną w formacie `RRRR-MM-DD GG:MM`. Plik jest nadpisywany przy każdym uruchomieniu playbooka, więc zawsze zawiera datę ostatniego przebiegu, także wtedy, gdy nie było nic do aktualizacji.

## 03_stan_serwerow.yml

Playbook tylko odczytuje dane z serwerów (niczego nie instaluje i nie odświeża cache apt) i zapisuje tabelę w pliku `stan_serwerow.md` w katalogu projektu.

```bash
ansible-playbook -i inventory.yml 03_stan_serwerow.yml
```

Tabela zawiera kolumny:

```
| Hostname | IP prywatne | IP publiczne | System | Pakiety do aktualizacji | Ostatnia aktualizacja | RabbitMQ |
```

**Hostname** to nazwa faktycznie ustawiona w systemie, więc od razu widać, czy zgadza się z nazwą w inventory. **IP prywatne** pochodzi z faktów Ansible, a **IP publiczne** z `ansible_host` w pliku `inventory.yml`. **System** to dystrybucja z wersją (np. `Ubuntu 24.04`).

**Pakiety do aktualizacji** to liczba z polecenia `apt list --upgradable` na podstawie aktualnego cache apt. Cache jest odświeżany codziennie przez system.

**Ostatnia aktualizacja** jest odczytywana z pliku `/var/log/ostatnia_aktualizacja.txt` na każdym serwerze, który zapisuje playbook `02_aktualizacja_pakietow.yml`. Jeśli pliku nie ma czyli playbook 02 nie był jeszcze uruchamiany, w tabeli pojawia się wpis `brak danych`.

**RabbitMQ** to wynik polecenia `systemctl is-active rabbitmq-server`, czyli `działa` albo `nie działa` z podaniem stanu usługi. Gdy serwer jest niedostępny, w jego wierszu pojawia się informacja `serwer niedostępny`, a pozostałe wiersze tabeli powstają normalnie.

Zalecana kolejność pracy: najpierw `02_aktualizacja_pakietow.yml`, potem `03_stan_serwerow.yml`, który pokaże aktualny stan po aktualizacji.

# Panel zarządzania RabbitMQ

Panel działa na porcie 15672 każdego węzła, ale ten port nie jest otwarty w Security Group. Używam pewnego sposobu dostępu, za pomocą tunelu SSH, który nie wymaga żadnych zmian w AWS i szyfruje ruch:

```bash
ssh -i keys/Krzysztof-key.pem -L 15672:localhost:15672 ubuntu@{ip_serwera_ubuntu} -N
```

Okno z tunelem należy zostawić otwarte, a w przeglądarce wejść na adres `http://localhost:15672` i zalogować się użytkownikiem `admin`.