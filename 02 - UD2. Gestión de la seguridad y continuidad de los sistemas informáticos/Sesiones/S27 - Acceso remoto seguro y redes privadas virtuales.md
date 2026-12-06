---
asignatura: Seguridad Informática
modulo: MF0486_3 - Seguridad en equipos informáticos
sesion: S27
duracion: 3 horas de teoría
estado: preparado
tags: [SI, acceso-remoto, VPN, autenticacion]
---

# S27. Acceso remoto seguro y redes privadas virtuales

## Objetivos
- Identificar riesgos del acceso remoto.
- Explicar qué aporta una VPN y qué no resuelve.
- Reconocer controles para proteger cuentas y dispositivos remotos.

## 1. ¿Qué es el acceso remoto?
Permite utilizar recursos de una organización desde una ubicación externa. Facilita teletrabajo y administración, pero amplía la superficie de ataque: el usuario puede conectarse desde redes no confiables, equipos compartidos o dispositivos desactualizados.

Riesgos habituales: robo de credenciales, equipos comprometidos, redes inalámbricas inseguras, exposición de servicios de administración y permisos excesivos.

## 2. VPN: concepto
Una red privada virtual (VPN) crea un canal lógico protegido sobre una red que no se considera confiable. Habitualmente proporciona cifrado, autenticación e integridad del tráfico entre extremos.

Una VPN no convierte automáticamente en seguro el equipo del usuario. Si el dispositivo tiene malware o la cuenta ha sido robada, el atacante podría utilizar el túnel legítimo. Tampoco sustituye la autorización: autenticar a una persona no significa que deba acceder a todos los recursos.

## 3. Modelos de VPN
- **Acceso remoto:** conecta un dispositivo o usuario con la red corporativa.
- **Sitio a sitio:** conecta redes completas, por ejemplo dos sedes.
- **Túnel completo:** el tráfico del dispositivo se dirige por la VPN.
- **Túnel dividido:** solo el tráfico destinado a ciertos recursos utiliza la VPN.

El túnel completo facilita aplicar controles centralizados, aunque aumenta consumo y dependencia del enlace corporativo. El dividido puede mejorar rendimiento, pero exige decidir cuidadosamente qué rutas quedan fuera.

## 4. Protocolos y componentes
Las soluciones modernas emplean protocolos que negocian cifrado y autentican extremos. IPsec suele proteger tráfico a nivel de red; TLS se utiliza en diversos accesos remotos. La seguridad depende de la configuración, versiones, algoritmos y gestión de claves, no solo del nombre del protocolo.

Componentes habituales: cliente VPN, concentrador o puerta de enlace, mecanismos de autenticación, políticas de rutas, registros y reglas de acceso.

## 5. Autenticación reforzada
Las contraseñas pueden ser robadas mediante phishing, reutilización o filtraciones. La autenticación multifactor (MFA) combina factores diferentes, como algo que se sabe, algo que se posee o una característica biométrica.

MFA reduce el riesgo, pero no lo elimina: la aprobación de solicitudes inesperadas, el robo de sesiones o el phishing en tiempo real pueden comprometer ciertos métodos. Se deben preferir métodos resistentes al phishing cuando estén disponibles y formar a los usuarios para rechazar solicitudes no iniciadas por ellos.

## 6. Principio de mínimo privilegio
El acceso remoto debe conceder únicamente los recursos necesarios para la función del usuario. Es preferible permitir acceso a una aplicación concreta que abrir toda la red. Las cuentas administrativas deben separarse de las cuentas de uso diario y utilizarse solo cuando sea necesario.

## 7. Seguridad del dispositivo
Controles recomendables:
- Sistema operativo y aplicaciones actualizados.
- Protección antimalware y cortafuegos local.
- Bloqueo de pantalla y cifrado del almacenamiento.
- Verificación del estado del dispositivo cuando la plataforma lo permita.
- Revocación rápida de dispositivos perdidos o de usuarios que dejan la organización.

## 8. Registro y respuesta
Registrar conexiones, identidad, hora, dirección de origen, resultado de autenticación y recursos utilizados. Proteger los registros frente a modificaciones y limitar su acceso. Alertar sobre patrones anómalos: ubicaciones incompatibles, intentos repetidos o accesos fuera del comportamiento esperado.

## Resumen
La VPN protege el canal, pero la seguridad requiere también identidad robusta, autorización mínima, dispositivos confiables, registros y respuesta ante incidentes.

## Preguntas de repaso
1. ¿Por qué una VPN no protege por sí sola un equipo infectado?
2. Compara túnel completo y dividido.
3. Diferencia autenticación y autorización.
4. ¿Qué aporta MFA y qué riesgos conserva?
5. Propón tres registros útiles para investigar un acceso remoto sospechoso.
