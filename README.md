# 🚀 Curso Básico de Apache Kafka

Repositorio con ejercicios prácticos de Apache Kafka realizados en **Mac M5 (Apple Silicon / ARM64)**.

## 📋 Contenido

| Archivo | Descripción |
|---|---|
| `01-instalacion.sh` | Ejercicio 1: Instalación y arranque de Kafka |
| `02-topicos.sh` | Ejercicio 2: Creación y gestión de tópicos |
| `03-productor-consumidor.sh` | Ejercicio 3: Productor y consumidor desde consola |
| `comandos-kafka.txt` | Referencia completa de comandos |

---

## ✅ Ejercicio 1: Instalación y arranque

**Objetivo:** instalar Kafka con Homebrew y verificar que el broker responde.

**Comandos practicados:**

~~~bash
brew install kafka                    # Instalar Kafka
brew services start kafka             # Arrancar como servicio
kafka-topics --version                # Ver versión instalada
kafka-topics --bootstrap-server localhost:9092 --list   # Verificar broker
~~~

**Aprendizaje clave:**
- Homebrew instala Kafka y Java automáticamente
- KRaft elimina la dependencia de ZooKeeper
- El broker escucha en `localhost:9092`
- Versión instalada: **Kafka 4.4.0**

---

## ✅ Ejercicio 2: Tópicos

**Objetivo:** crear un tópico y verificar su existencia.

**Comandos practicados:**

~~~bash
kafka-topics --create \
  --topic ventas \
  --bootstrap-server localhost:9092 \
  --partitions 1 \
  --replication-factor 1

kafka-topics --list --bootstrap-server localhost:9092
kafka-topics --describe --topic ventas --bootstrap-server localhost:9092
~~~

**Aprendizaje clave:**
- Un tópico es una categoría donde se publican eventos
- `--partitions` define el paralelismo
- `--replication-factor` define cuántas copias hay
- `--describe` muestra líder, réplicas e ISR

---

## ✅ Ejercicio 3: Productor y consumidor

**Objetivo:** enviar y leer mensajes desde la terminal.

**Comandos practicados:**

~~~bash
# Terminal 1: productor
kafka-console-producer --topic ventas --bootstrap-server localhost:9092
# Escribir:
# producto1,2,5000
# producto2,1,7000
# producto3,5,12000
# Salir con Ctrl+C

# Terminal 2: consumidor
kafka-console-consumer --topic ventas \
  --bootstrap-server localhost:9092 \
  --from-beginning
~~~

**Aprendizaje clave:**
- Los productores escriben, los consumidores leen
- `--from-beginning` lee desde el primer evento
- Los eventos persisten aunque se consuman
- El consumidor crea un grupo automáticamente (`console-consumer-XXXXX`)

---

## ✅ Ejercicio 4: Grupos de consumidores

**Objetivo:** inspeccionar los grupos de consumidores creados.

**Comandos practicados:**

~~~bash
kafka-consumer-groups --bootstrap-server localhost:9092 --list
kafka-consumer-groups --bootstrap-server localhost:9092 --describe --group console-consumer-70472
~~~

**Aprendizaje clave:**
- Un grupo de consumidores coordina la lectura entre varias instancias
- Kafka recuerda el offset consumido por grupo
- Permite escalar consumidores horizontalmente

---

## 🧹 Limpieza

~~~bash
brew services stop kafka
kafka-topics --delete --topic ventas --bootstrap-server localhost:9092
~~~

---

## ⚠️ Notas importantes (zsh / Mac M5)

- En **zsh interactivo**, el símbolo `#` **no comenta líneas**. Solo funciona dentro de archivos `.sh`
- Apple Silicon usa binarios **arm64** nativos
- Si el puerto `9092` está ocupado, verificar con `lsof -i :9092`
- El consumidor imprime un aviso de KIP-848 (rebalance protocol); es informativo, no un error

---

## 🚀 Cómo usar este repositorio

~~~bash
git clone https://github.com/parisollie/KakfkaAx.git
cd KakfkaAx

chmod +x 01-instalacion.sh 02-topicos.sh 03-productor-consumidor.sh
./01-instalacion.sh
./02-topicos.sh
./03-productor-consumidor.sh
~~~

---

## 📚 Referencias

- [Documentación oficial de Apache Kafka](https://kafka.apache.org/documentation/)
- [Quick Start de Kafka](https://kafka.apache.org/quickstart)
- [KRaft mode](https://kafka.apache.org/documentation/#kraft)
- [KIP-848: Consumer Rebalance Protocol](https://kafka.apache.org/documentation/#consumer_rebalance_protocol)

---

**Autor:** Paul Felix  
**Fecha:** Diciembre 2026
