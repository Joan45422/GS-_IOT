Joan Ferreira rm 562913 e Gabriel Salles rm 563584

O projeto é um Monitor Inteligente de Pausas e Fadiga (Sinalização IoT), focado no tema de Saúde e Bem-estar no Trabalho, especificamente no controle de fadiga e implementação de pausas inteligentes. O problema central abordado é a fadiga visual e mental em ambientes de trabalho digital devido à falta de lembretes de descanso automatizados e objetivos, o que leva à exaustão e à queda de produtividade.

A solução proposta utiliza um ESP32 Dev Module e um LED RGB de Ânodo Comum para criar um sistema de sinalização inteligente e não intrusivo. O dispositivo alterna automaticamente a cada 10 segundos entre dois estados de alerta: a cor Amarela (Sinal 1) indica que uma pausa é recomendada, e a cor Vermelha (Sinal 0) indica que uma pausa é extremamente recomendada. A lógica de controle do LED é de Ânodo Comum, significando que analogWrite(pin, 0) liga o pino e 255 desliga, com a cor Amarela sendo obtida por R: 0, G: 0, B: 255 e a Vermelha por R: 0, G: 255, B: 255.

A funcionalidade IoT é implementada via MQTT utilizando o Adafruit IO. O ESP32 conecta-se à rede Wi-Fi (WLAN_SSID: "WWW.ALRTI.COM.BR", WLAN_PASS: "Suporte2013@") usando as credenciais do usuário (AIO_USERNAME: "Joanzin", AIO_KEY: "aio_wDfu08tkKx0B5u6p9yeIKqssXiqj"). A cada troca de cor, o dispositivo publica o sinal numérico (1 ou 0) no Feed Joanzin/feeds/status-pausa do Adafruit IO. Isso permite o monitoramento remoto da cadência das pausas.

O impacto e a relevância do projeto residem na promoção da ergonomia cognitiva e na prevenção de lesões como LER, ao fornecer lembretes visuais claros e automatizados. O monitoramento objetivo do status da pausa (via Adafruit IO) incentiva o equilíbrio profissional. O sistema é altamente extensível e se alinha com o futuro do trabalho, podendo integrar sensores biométricos ou de postura para evoluir de uma temporização fixa para um sistema de pausa verdadeiramente inteligente.



#include <WiFi.h> // Para ESP32
#include "Adafruit_MQTT.h"
#include "Adafruit_MQTT_Client.h"

/************************* Configurações WiFi *************************/
#define WLAN_SSID       "WWW.ALRTI.COM.BR" // SSID da sua rede WiFi
#define WLAN_PASS       "Suporte2013@" // Senha da sua rede WiFi

/************************* Configurações Adafruit IO *************************/
#define AIO_SERVER      "io.adafruit.com"
#define AIO_SERVERPORT  1883
#define AIO_USERNAME    "Joanzin" // Seu nome de usuário no Adafruit IO
#define AIO_KEY         "aio_wDfu08tkKx0B5u6p9yeIKqssXiqj" // Sua chave (AIO_KEY)

/************************* Configurações do LED *************************/
// Os valores de 0 e 255 são invertidos para LED RGB de ânodo comum
const int redPin = 14; 
const int greenPin = 27; 
const int bluePin = 26; 

// Variáveis para controle da pausa
unsigned long previousMillis = 0; // Armazena o último momento em que a cor foi trocada
const long interval = 10000;      // 10 segundos (para a troca de cores)

// Variáveis para rastrear o estado da cor com valores simplificados:
// 1 = AMARELO (Pausa Recomendada)
// 0 = VERMELHO (Pausa Extremamente Recomendada)
int corAtual = 1; // Começa com Amarelo (1)

/************************* Instância MQTT e Feeds *************************/
WiFiClient client;
Adafruit_MQTT_Client mqtt(&client, AIO_SERVER, AIO_SERVERPORT, AIO_USERNAME, AIO_KEY);

// Define o Feed onde o código publicará o status da cor.
// Certifique-se de que este Feed ("status-pausa") está criado no Adafruit IO na sua conta "Joanzin".
Adafruit_MQTT_Publish statusFeed = Adafruit_MQTT_Publish(&mqtt, AIO_USERNAME "/feeds/status-pausa"); 

/************************* Funções *************************/

// Função para tentar reconectar ao MQTT
void MQTT_connect() {
  int8_t ret;

  if (mqtt.connected()) {
    return;
  }

  Serial.print("Conectando ao MQTT... ");

  while ((ret = mqtt.connect()) != 0) { // loop até conectar
    Serial.println(mqtt.connectErrorString(ret));
    Serial.println("Reconectando em 5 segundos...");
    mqtt.disconnect();
    delay(5000); // espera 5 segundos
  }
  Serial.println("Conectado ao MQTT!");
}

// Função para acender o LED (lógica Ânodo Comum: 0=LIGADO, 255=DESLIGADO)
void setCor(int r, int g, int b) {
  analogWrite(redPin, r);
  analogWrite(greenPin, g);
  analogWrite(bluePin, b);
}

// Função para aplicar o Amarelo (Pausa Recomendada)
void setAmarelo() {
  // Amarelo = Vermelho (0) + Verde (0). Azul Desligado (255)
  setCor(0, 0, 255); 
  Serial.println("Cor: AMARELO (Pausa Recomendada) - Sinal 1");
}

// Função para aplicar o Vermelho (Pausa Extremamente Recomendada)
void setVermelho() {
  // Vermelho = Vermelho (0). Verde e Azul Desligados (255)
  setCor(0, 255, 255); 
  Serial.println("Cor: VERMELHO (Pausa Extremamente Recomendada) - Sinal 0");
}


/************************* Setup e Loop *************************/

void setup() {
  Serial.begin(115200);
  delay(10);
  pinMode(redPin, OUTPUT);
  pinMode(greenPin, OUTPUT);
  pinMode(bluePin, OUTPUT);

  // Inicializa o LED desligado (todos em 255 - Ânodo Comum)
  setCor(255, 255, 255); 

  // Conexão Wi-Fi
  Serial.print("Conectando-se a: ");
  Serial.println(WLAN_SSID);
  WiFi.begin(WLAN_SSID, WLAN_PASS);

  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }

  Serial.println();
  Serial.println("WiFi conectado!");
  Serial.print("Endereço IP: ");
  Serial.println(WiFi.localIP());

  // Define a cor inicial
  setAmarelo(); 
  corAtual = 1; // Começa como 1 (Amarelo)
}

void loop() {
  // Garante a conexão MQTT
  MQTT_connect();
  // Processa pacotes MQTT para manter a conexão viva
  mqtt.processPackets(100); 

  unsigned long currentMillis = millis();

  // Lógica para alternar a cor a cada 10 segundos
  if (currentMillis - previousMillis >= interval) {
    previousMillis = currentMillis; 

    // Troca a cor
    if (corAtual == 1) { // Se for Amarelo (1), muda para Vermelho (0)
      setVermelho();
      corAtual = 0; 
      // CORREÇÃO: Converte 'corAtual' para 'int32_t' para resolver a ambiguidade.
      statusFeed.publish((int32_t)corAtual); // Publica o número 0 no Adafruit IO
    } else { // Se for Vermelho (0), muda para Amarelo (1)
      setAmarelo();
      corAtual = 1; 
      // CORREÇÃO: Converte 'corAtual' para 'int32_t' para resolver a ambiguidade.
      statusFeed.publish((int32_t)corAtual); // Publica o número 1 no Adafruit IO
    }
  }
}
