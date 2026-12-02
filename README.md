# Proyecto-Reto-5-Anzuelo-en-el-hotel-en-el-Hotel-Casa-Bah-a-
Historia. Un hotel boutique del Casco Viejo depende de su sistema de reservas en línea. Desde hace una semana, el log del servidor muestra miles de intentos de acceso SSH desde países donde el hotel no tiene clientes. El dueño no quiere solo bloquear: "Quiero saber que son y que buscan" Desarrollado en conjunto por JR,CV & JL.

Pregunta esencial. ¿Cómo convertir al atacante en una fuente de inteligencia sin poner en riesgo los
sistemas reales?

Reto. Desplegar un señuelo que capture la actividad del atacante, enriquecerla con inteligencia de
amenazas y bloquear de forma automática a esa IP en los sistemas reales en menos de 2 minutos.

Objetivo general. Implementar un esquema de engaño y automatización defensiva con Cowrie, CTI y
respuestas automatizadas en Wazuh, para detectar y contener ataques de forma temprana.

Objetivos específicos.
1. Desplegar Cowrie en Docker y publicarlo hacia la WAN con la VIP del FortiGate (puerto 22
externo hacia 2222 interno), sin exponer el SSH real.
2. Enviar los logs JSON de Cowrie a Wazuh y crear reglas para inicio de sesión, comandos y
descargas.
3. Enriquecer indicadores con CTI (VirusTotal, AbuseIPDB, AlienVault OTX) o con una lista local de
IOC.
4. Automatizar: respuesta activa que bloquea la IP en UBU-SOC y WIN-SRV22, y notificación por
webhook (Telegram o Discord).
5. Elaborar un perfil del atacante: credenciales probadas, comandos, archivos y técnicas ATT&CK.
   
Resultados de aprendizaje. Al finalizar, el estudiante:
• Explica el valor y los riesgos de un honeypot de interacción media.
• Integra fuentes de CTI y distingue un indicador confiable de uno ruidoso.
• Diseña un flujo SOAR básico (disparador, enriquecimiento, decisión, acción, notificación).
• Elabora un informe de inteligencia breve sobre el atacante.

Alcance mínimo. Cowrie integrado a Wazuh, 3 reglas, 1 respuesta activa, perfil del atacante.
Alcance de excelencia. Shuffle SOAR en Docker, integración nativa de VirusTotal en Wazuh, honeypot en
la DMZ usando la tercera interfaz del FortiGate.

Validación e incidente simulado. Fuerza bruta SSH con Hydra desde Kali, inicio de sesión en el señuelo,
descarga de un archivo de prueba EICAR. Nota: como Kali usa IP privada, las consultas CTI externas no
devolverán datos; se usa una lista local de IOC y se demuestra la consulta con una IP pública conocida de
listas de abuso.
