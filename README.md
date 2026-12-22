<p align="center"><img src="assets/icon.png" width="96" alt="Expedix"></p>

# Expedix

Aplicación de escritorio para **Windows** dirigida a abogados colombianos. Con ella puede llevar el control de sus expedientes, las etapas de cada proceso con su fecha de inicio y su fecha final, los documentos anexos y los **vencimientos de términos**. Le avisa con **notificaciones de Windows** antes de que un término venza.

Funciona **sin internet** y guarda la información en su computador. Solo necesita conexión para actualizarse y para las funciones de compartir, que son **opcionales**: el portal del cliente, usar su cuenta en varios equipos, conversar y trabajar con otros abogados. Lo que se comparte viaja **cifrado**.

Este documento corresponde a la versión **1.22.0**. Los cambios de cada versión están en [Publicaciones](https://github.com/OpTicXit/JurisControl-releases/releases).

> **Antes se llamaba JurisControl.** Si ya lo tenía instalado, se actualiza solo a Expedix y conserva sus cuentas, expedientes y documentos.

---

## Contenido
1. [Descargar e instalar](#1-descargar-e-instalar)
2. [Actualizaciones](#2-actualizaciones)
3. [Funciones](#3-funciones)
4. [Compartir y trabajar con otros](#4-compartir-y-trabajar-con-otros)
5. [Guía rápida de uso](#5-guía-rápida-de-uso)
6. [Cómo se cuentan los términos](#6-cómo-se-cuentan-los-términos)
7. [Sus datos y respaldos](#7-sus-datos-y-respaldos)
8. [Preguntas frecuentes](#8-preguntas-frecuentes)
9. [Para desarrolladores](#9-para-desarrolladores)

---

## 1. Descargar e instalar

**Requisitos:** Windows 10 u 11 de 64 bits. No requiere permisos de administrador.

1. Entre a la página de descargas: **https://github.com/OpTicXit/JurisControl-releases/releases/latest**
2. En la sección **Assets**, descargue el archivo `Expedix-Instalador-X.Y.Z.exe` (X.Y.Z es el número de versión).
3. Abra el archivo descargado y siga los pasos del instalador. Puede elegir la carpeta de instalación.
4. Si Windows SmartScreen muestra el aviso *"Windows protegió su PC"*, haga clic en **Más información → Ejecutar de todas formas**. El aviso aparece porque el instalador no tiene una firma digital comercial; no indica un problema con el programa.
5. Al terminar se crean accesos directos en el **Escritorio** y en el **menú Inicio**.

**Al abrirlo por primera vez** puede elegir entre:
- **Crear su cuenta**, si es nuevo en Expedix.
- **Ya tengo cuenta en otro equipo**, si activó *Usar en varios equipos*.
- **Tengo un respaldo**, si formateó o cambió de computador y guardó una copia (vea la [sección 7](#7-sus-datos-y-respaldos)).

> No descargue los archivos `latest.yml` ni `.blockmap` de la página de descargas. El programa los usa internamente para actualizarse.

## 2. Actualizaciones

Expedix se mantiene al día solo:

- **Al iniciar** y luego **cada 6 horas**, busca si hay una versión nueva.
- Si la encuentra, la **descarga en segundo plano** y comprueba que el archivo esté completo y sin alteraciones.
- Cuando la descarga termina, aparece una notificación de Windows y el botón **Actualizar** de la barra lateral cambia para **instalarla**.
- Al pulsarlo, el programa se cierra, instala la nueva versión y vuelve a abrirse. Si prefiere no reiniciar en ese momento, la actualización se instala la próxima vez que cierre Expedix por completo.

Si una actualización es **urgente** (corrige un problema importante), Expedix la anuncia en el centro de la pantalla con un botón **Instalar ahora**, incluso en la pantalla de inicio de sesión.

**Buscar una actualización a mano:**
- Botón **Actualizar**, en la parte inferior de la barra lateral.
- **Configuración → Alertas y sistema → Buscar actualizaciones**, donde también se ve el estado (buscando, descargando, al día).
- Clic derecho en el ícono de Expedix junto al reloj → **Buscar actualizaciones**.

**Sus expedientes, documentos y configuración no se tocan al actualizar.** Se guardan aparte, en `%APPDATA%\Expedix` y en `Documentos\Expedix Anexos`. Al pasar de la versión 1.0 a una versión con cuentas, el programa le pide crear su cuenta y sus expedientes pasan a ella.

## 3. Funciones

**Cuentas por abogado**
- Cada abogado entra con su **usuario y contraseña** y solo ve sus propios clientes, expedientes y documentos. En un mismo computador puede haber varias cuentas.
- La contraseña debe tener al menos 10 caracteres, con mayúscula, minúscula, número y símbolo, y no puede contener el usuario. El formulario muestra qué falta mientras escribe, y el botón con forma de ojo deja ver lo escrito.
- Los datos de cada cuenta se guardan **cifrados** con su contraseña.
- Al crear la cuenta se entrega un **código de recuperación**. Si olvida la contraseña, ese código permite crear una nueva sin perder nada.
- **Recordar sesión en este equipo:** el programa entra solo y las alertas funcionan desde que Windows arranca.
- El usuario y la contraseña se cambian en **Configuración → Mi cuenta**, sin perder información.

**Expedientes**
- Datos del cliente: nombre, tipo y número de documento, teléfono, correo, dirección y ciudad.
- Datos del proceso: radicado, tipo de caso, entidad, juzgado, fecha de apertura, honorarios, estado (Activo, En espera, Cerrado, Archivado) y prioridad.
- Información adicional de texto libre, que se guarda mientras escribe.
- La lista de expedientes se filtra por estado, área, etapa y términos, y se ordena con un clic en **Cliente**, **Radicado** o **Próximo término**. Los filtros y el orden se conservan en ese computador hasta que pulse **Quitar filtros** o los cambie; el texto que busca no se guarda.
- Bitácora de actuaciones: el programa registra algunos hechos solo (por ejemplo, cuando se finaliza una etapa) y usted puede agregar notas propias.

**Áreas del derecho y perfil profesional**
- Al crear la cuenta, el abogado indica su **función** (litigante, asesor, abogado de empresa…) y las **áreas** en las que trabaja. Puede cambiarlas en **Configuración → Mi cuenta → Cambiar perfil**.
- **Cada expediente tiene su propia área**, porque un abogado puede llevar casos de varias materias. El área define las etapas que se sugieren, el flujo estándar, los tipos de caso y los nombres de los campos. Por ejemplo, en Penal el radicado se llama "Noticia criminal (SPOA)" y en Contratos, "N.º o referencia del contrato".
- Áreas disponibles: Laboral y seguridad social, Constitucional, Civil y familia, Penal, Administrativo, Tributario, Contratos y empresas, y **Otra área** (etapas y plazos personalizados).

**Etapas del proceso**, cada una con fecha de inicio, fecha final, estado (Pendiente, En curso, Finalizada, Suspendida), observaciones y campos propios. Además pueden tener:
- **Hora**, para audiencias y reuniones.
- **Término fatal** (caducidad, recurso o contestación): se marca con "⚠ Término fatal", avisa **desde 10 días antes** y usa el sonido de vencimiento.
- **Repetición** cada mes o cada año: al finalizar la etapa, se programa la siguiente.

El Panel le avisa si tiene etapas abiertas **sin fecha final**, porque esas no generan alertas; el botón **Poner fechas** lo resuelve.

Términos sugeridos por área (orientativos; el abogado siempre puede cambiarlos):

| Área | Etapa | Término sugerido | Norma de referencia |
|---|---|---|---|
| Laboral y seg. social | Derecho de petición | 15 días hábiles | Ley 1755 de 2015, art. 14 |
| Laboral / Constitucional | Acción de tutela | 10 días hábiles | Decreto 2591 de 1991, art. 29 |
| Laboral / Constitucional | Impugnación de tutela | 20 días hábiles | Decreto 2591 de 1991, arts. 31 y 32 |
| Laboral / Constitucional | Incidente de desacato | 10 días hábiles | Decreto 2591 de 1991, arts. 27 y 52 |
| Laboral y seg. social | Calificación PCL, Juntas de Invalidez, pago | Lo define usted | Decreto 019 de 2012, art. 142; Decreto 1072 de 2015 |
| Laboral y seg. social | Contestación de demanda laboral ⚠ | 10 días hábiles | CPTSS, art. 74 |
| Varias | Notificación personal electrónica | 2 días hábiles | Ley 2213 de 2022, art. 8 |
| Civil y familia | Contestación (proceso verbal) ⚠ | 20 días hábiles | CGP, art. 369 |
| Civil y familia | Contestación (verbal sumario) ⚠ | 10 días hábiles | CGP, art. 391 |
| Civil y familia | Excepciones en proceso ejecutivo ⚠ | 10 días hábiles | CGP, art. 442 |
| Civil y familia | Recurso de reposición ⚠ | 3 días hábiles | CGP, art. 318 |
| Civil y familia | Recurso de apelación ⚠ | 3 días hábiles | CGP, art. 322 |
| Penal | Término de libertad por vencimiento ⚠ | Lo define usted (días calendario) | Ley 906 de 2004, art. 317 |
| Penal | Apelación de sentencia (sustentación escrita) ⚠ | 5 días hábiles | Ley 906 de 2004, art. 179 |
| Administrativo | Recursos contra acto administrativo ⚠ | 10 días hábiles | CPACA, art. 76 |
| Administrativo | Silencio administrativo negativo | 3 meses | CPACA, art. 83 |
| Administrativo | Conciliación extrajudicial (requisito previo) | Lo define usted | Ley 2220 de 2022 |
| Administrativo | Caducidad: nulidad y restablecimiento ⚠ | 4 meses | CPACA, art. 164-2-d |
| Administrativo | Caducidad: reparación directa ⚠ | 2 años | CPACA, art. 164-2-i |
| Administrativo | Contestación de demanda ⚠ | 30 días hábiles | CPACA, art. 172 |
| Tributario | Respuesta a requerimiento especial ⚠ | 3 meses | Estatuto Tributario, art. 707 |
| Tributario | Recurso de reconsideración ⚠ | 2 meses | Estatuto Tributario, art. 720 |
| Tributario | Firmeza de la declaración | 3 años (regla general) | Estatuto Tributario, art. 714 |
| Tributario | Vencimiento tributario (cada año) | Según el calendario tributario | Decreto anual |
| Contratos y empresas | Renovación de matrícula mercantil (cada año) | Hasta el 31 de marzo | Código de Comercio, art. 33 |
| Contratos y empresas | Asamblea ordinaria (cada año) | Lo define usted | Código de Comercio, art. 422 |
| Contratos y empresas | Vencimiento de contrato, obligación periódica | Según lo pactado | — |
| Todas | Audiencia (con hora), Otra actuación | Lo define usted | — |

⚠ = término fatal.

**Documentos y anexos**
- Adjunte **cualquier tipo de archivo** a un expediente y, si quiere, a una etapa: archivos sueltos o **carpetas completas**. También puede arrastrarlos a la franja de documentos.
- El programa guarda **una copia** en `Documentos\Expedix Anexos\<nombre del cliente>\`, así que puede mover o borrar el original sin perder el anexo.
- **Organización por tema:** Expedix puede ordenar los documentos en carpetas como «Tutela», «Pruebas médicas» o «Poderes». Lee los PDF y los Word **en su computador**, sin enviar nada a internet, y le muestra cómo quedarán antes de mover algo. También puede organizarlos por tipo de archivo, conservar sus carpetas o dejarlos sueltos.
- **Categorías:** poder, documento de identidad, historia clínica, dictamen, fallo o auto, recurso, demanda, contrato de honorarios, entre otras. Se llenan solas cuando Expedix reconoce el documento, y usted puede cambiarlas.
- En la ficha, los documentos se ven **en columnas por tipo de archivo** o en lista por categoría.
- **Archivos:** todos los documentos, por cliente, con filtro por tipo. PDF, imágenes, audios, videos y textos se ven dentro de Expedix; los demás, como Word o Excel, se abren con el programa del computador.
- **Importar archivos:** en **Archivos › Importar archivos** puede traer documentos sin tener todavía un expediente y asignarlos después.
- **Bandeja de entrada:** reúne los archivos que sus clientes le envían desde el portal. Puede verlos, agregarlos al expediente o descartarlos.
- **Documentos que no aparecen:** si un archivo se movió o se borró, Expedix lo busca en su computador y lo copia de nuevo a la carpeta del cliente. También está el botón **Buscar documentos faltantes**.
- **Asistente de archivos:** si un documento no se puede ver, le explica por qué y propone soluciones. Reconoce el tipo real de cada archivo por su contenido, corrige extensiones equivocadas (por ejemplo, “.pdf(2)”), repara algunos PDF guardando una copia del original y avisa cuando un archivo es solo la página de un visor en línea (OneDrive, Google Drive) y no el documento.
- **Buscador** (menú **Buscar** o **Ctrl + F**): encuentra clientes, expedientes y documentos escribiendo cualquier dato (nombre, cédula, radicado, entidad, nombre del archivo…), con o sin tildes. Puede filtrar solo documentos o una categoría.

**Papelera y protección contra borrados**
- Los expedientes y documentos que elimine van a la **Papelera**, donde puede **restaurarlos durante 30 días**. Después se borran solos.
- **Copia automática diaria** (opcional) a la carpeta que elija: una USB, OneDrive o Google Drive. Solo copia los documentos nuevos o modificados, y los que borre siguen guardados en esa copia.
- **Voy a formatear o cambiar de computador:** copia todo a una USB y comprueba cada archivo. Vea la [sección 7](#7-sus-datos-y-respaldos).

**Alertas y notificaciones**
- Avisos de Windows para términos **vencidos**, que **vencen hoy** o que están **próximos a vencer** (por defecto, con 3 días de anticipación; usted puede cambiarlo).
- **Sonidos propios** de Expedix: uno insistente para términos vencidos o que vencen hoy, uno suave para avisos de próximos vencimientos y recordatorios, y uno alegre cuando hay una actualización lista. Puede escucharlos o desactivarlos en **Configuración → Alertas y sistema**.
- Centro de notificaciones dentro de la app, con contador de alertas sin leer.
- Recordatorios personales con fecha y hora.
- Sigue funcionando desde la **bandeja del sistema** (junto al reloj) aunque cierre la ventana, y puede **iniciar con Windows**.

**Interfaz**
- **Diseño de vidrio** sobre un fondo de oficina jurídica, con tema **claro u oscuro** (botón sol/luna de la barra superior).
- **Colores a su gusto:** siete paletas o su propio color, en **Configuración → Mi cuenta**. Los colores de los vencimientos conservan su significado.
- **Estilos de temporada** en los meses de celebración y **mensaje del día** con un dato curioso. Los dos se pueden apagar.
- **Modo liviano:** quita transparencias, fondo y animaciones para que el programa vaya más rápido. En computadores modestos se activa solo.
- **La ventana** se abre con el tamaño y en el lugar donde la dejó.
- **Guía del programa:** un recorrido paso a paso la primera vez que entra. Puede verla de nuevo con el botón **?** de la barra superior.
- **Novedades:** después de cada actualización, una ventana le muestra lo nuevo y las correcciones. El historial está en **Configuración → Alertas y sistema → Ver novedades**.
- **Servicio al cliente:** el botón **Soporte** (barra lateral, Configuración y pantalla de inicio) abre una conversación de WhatsApp con el +57 302 443 2590.
- Si Windows tiene activado “reducir animaciones”, Expedix lo respeta.

**Herramientas**
- Panel con próximos vencimientos y recordatorios del día.
- Calendario mensual de vencimientos.
- Calculadora de términos en días hábiles o calendario.
- Reportes por estado y exportación a Excel (CSV) de expedientes y términos.
- Atajos: **Ctrl + N** crea un expediente y **Ctrl + F** abre el buscador.

## 4. Compartir y trabajar con otros

Todo esto es **opcional** y necesita internet, salvo *Pasar expedientes*. El portal se activa en la ficha de cada expediente; los mensajes, en el menú **Mensajes**; lo demás, en **Configuración → Trabajar con otros**.

| Si quiere… | Use | Qué pasa |
|---|---|---|
| Que su cliente vea cómo va el caso | **Portal del cliente** | Consulta etapas, estado y una nota suya en una página web |
| Conversar con otros abogados | **Mensajes** | Agrega amigos con un código y se escriben, sin compartir expedientes |
| Usar su cuenta en dos o más computadores suyos | **Usar en varios equipos** | Los expedientes se mantienen al día solos |
| Que los abogados de su oficina vean y editen todo | **Asociar cuentas** | Hasta 6 cuentas comparten todos los expedientes |
| Que otro abogado revise sus expedientes por un rato | **Compartir expedientes** | Acceso por 4 horas, de solo lectura si usted no autoriza más |
| Llevar un solo caso entre varios | **Trabajo en equipo** | Hasta 5 abogados editan ese expediente |
| Entregar sus expedientes a otra cuenta | **Pasar expedientes a otra cuenta** | Un archivo cifrado que solo abre esa cuenta, sin internet |

**Portal del cliente**
- El cliente entra con un **código** y una **clave** que usted le envía, por ejemplo por WhatsApp. Es gratis para los dos.
- También puede **enviarle documentos**: hasta 10 archivos por envío, de máximo 8 MB cada uno. Llegan a su **Bandeja de entrada**.
- Puede dejar de compartir o cambiar la clave cuando quiera.

**Mensajes y amigos**
- En **Mensajes**, escriba el nombre que verán sus colegas y pulse **Activar mensajes**. Recibe un **código de amigo** como `9CAV-9662-AUEP-CJC6`.
- Para agregar a alguien, pulse **Agregar amigo** y escriba su código. Solo pueden conversar cuando esa persona acepte la solicitud.
- **No hay directorio:** solo lo encuentra quien tenga su código. Puede cambiarlo cuando quiera sin perder a sus amigos.
- **Expedix no comprueba los nombres.** Acepte solo a quien conozca; en la solicitud aparece el código para confirmarlo por otro medio.
- Con la conversación abierta, los mensajes llegan en unos 3 segundos; con Expedix a la vista, en unos 15, y en segundo plano, en cerca de un minuto. Sin internet, salen al volver la conexión.
- Puede poner apodos, favoritos, silenciar, mostrarse **Ocupado** o **Invisible**, bloquear, buscar en la conversación y borrar un mensaje para los dos. "Leído" viene apagado.
- Límites: 200 amigos, 20 solicitudes al día y 2.000 caracteres por mensaje. Solo texto: todavía no se envían archivos ni hay grupos.
- Los mensajes esperan **30 días** en el servidor. Un computador que pase más tiempo sin conectarse no recibe los anteriores.

**Usar en varios equipos**
- Actívelo en el primer computador y, en el otro, elija **Ya tengo cuenta en otro equipo** en la pantalla de inicio.
- Los expedientes, etapas y recordatorios quedan guardados en la nube, cifrados con su cuenta.
- **Los documentos no se guardan en la nube:** pasan cifrados de un computador al otro mientras los dos tienen Expedix abierto. Los de más de 25 MB se copian a mano. Por eso esta función **no reemplaza un respaldo**.

**Compartir, equipo y oficina**
- Al compartir expedientes, usted acepta a cada persona, ve lo que revisa y puede retirarle el acceso. Al vencer el tiempo, los expedientes y documentos desaparecen de su computador.
- Al compartir expedientes o trabajar en equipo, sus honorarios, sus recordatorios y el portal del cliente siguen siendo solo suyos.
- **Asociar cuentas** sí comparte también los recordatorios de los expedientes.

> Antes de compartir datos de sus clientes, confirme que tiene autorización para hacerlo (Ley 1581 de 2012).

## 5. Guía rápida de uso

1. **Cree su cuenta** la primera vez que abra el programa y marque sus áreas del derecho. **Guarde el código de recuperación** (en un archivo fuera del computador o impreso): es la única forma de entrar si olvida la contraseña. Si ya usaba Expedix 1.0 en ese equipo, sus expedientes pasan a esta primera cuenta.
2. **Configure sus datos:** en **Configuración → Mi cuenta** escriba su nombre y tarjeta profesional. En **Alertas y sistema** elija con cuántos días de anticipación quiere los avisos. Pulse **Probar notificación** para confirmar que Windows muestra los avisos.
3. **Active la copia automática diaria:** **Configuración → Documentos y respaldo → Elegir carpeta** (por ejemplo, su carpeta de OneDrive).
4. **Cree un expediente:** **Expedientes → Nuevo expediente**. Solo el nombre del cliente es obligatorio.
5. **Agregue una etapa:** dentro del expediente, en la pestaña **Etapas y términos**, elija el tipo. El programa propone el término legal y calcula la fecha final; usted puede cambiar ambos.
6. **Adjunte documentos:** en la pestaña **Documentos y anexos**, elija archivos o una carpeta, o arrástrelos. Expedix le propone cómo organizarlos.
7. **Cierre la etapa** cuando termine, con **Finalizar**. Las etapas finalizadas y los expedientes cerrados o archivados dejan de generar alertas.
8. **Revise el Panel** cada día, o deje que las notificaciones le avisen.

## 6. Cómo se cuentan los términos

- El conteo empieza **el día siguiente** a la fecha de inicio.
- Los **días hábiles** excluyen sábados, domingos y **festivos de Colombia**: los fijos, los que se trasladan al lunes por la Ley Emiliani (Ley 51 de 1983) y los que dependen de la Pascua.
- Si activa **Descontar vacancia judicial** en Configuración → Alertas y sistema, también se descuentan del 20 de diciembre al 10 de enero y de lunes a miércoles de Semana Santa.
- Los términos en **meses o años** van **de fecha a fecha**: vencen el mismo número de día del mes correspondiente. Si ese mes no tiene ese día (por ejemplo, 31 de enero + 1 mes), vencen el último día del mes. El programa **no** corre la fecha al siguiente día hábil cuando cae en fin de semana o festivo: le avisa en la fecha más temprana posible, por prudencia.
- Los términos en **días calendario** (por ejemplo, los de libertad en penal) cuentan todos los días.

> **Importante:** los términos sugeridos son **orientativos**. Verifique siempre la norma aplicable y lo que disponga el despacho. Expedix no reemplaza el criterio del abogado.

## 7. Sus datos y respaldos

**Dónde está cada cosa**

| Qué | Dónde | ¿Cifrado? |
|---|---|---|
| Expedientes, etapas, recordatorios y configuración | `%APPDATA%\Expedix\cuentas\<cuenta>\datos.json` | Sí |
| Conversaciones con otros abogados | `chat.json`, en la carpeta de la cuenta | Sí |
| Documentos | `Documentos\Expedix Anexos\<cliente>` | No, para que Word, Excel o el lector de PDF puedan abrirlos |
| Documentos eliminados (30 días) | `papelera\`, en la carpeta de la cuenta | No |
| Copia automática diaria de los datos (últimos 15 días) | `respaldos\`, en la carpeta de la cuenta | Sí |

Si hay varias cuentas en el computador, los documentos de las demás van en `Documentos\Expedix Anexos\Cuenta <usuario>`. En **Configuración → Documentos y respaldo** están los botones **Abrir carpeta de datos** y **Abrir carpeta de anexos**.

**Copiar solo la carpeta de documentos no es un respaldo completo:** no incluye etapas, términos, notas ni recordatorios.

### Formatear o cambiar de computador

**En el computador actual:**
1. Conecte una USB o un disco externo.
2. En **Configuración → Documentos y respaldo**, pulse **Voy a formatear o cambiar de computador** y elija la USB.
3. Espere el resultado. Expedix copia expedientes, recordatorios, conversaciones, documentos y papelera, y comprueba que cada archivo quedó idéntico.
4. **No formatee** si le dice que algo no se pudo copiar o que faltan documentos en ese computador: le muestra cuáles son.
5. Si hay otras cuentas en el computador, cada una debe hacer su propio respaldo.

**En el computador nuevo o ya formateado:**
1. Instale Expedix y conecte la USB.
2. En la pantalla de inicio elija **Tengo un respaldo** y seleccione la carpeta `Expedix-respaldo-…` o la USB.
3. Si usaba *Varios equipos*, entre con su cuenta de siempre. Si no, cree su cuenta; puede usar el mismo usuario.
4. Abra algunos documentos para confirmar que todo está antes de borrar el respaldo.

### Otras copias
- **Copia automática diaria a una carpeta:** cada día copia los datos y los documentos nuevos o modificados a la USB, OneDrive o Google Drive que elija. **Copiar ahora** la actualiza en el momento y le dice si algún documento no se pudo copiar. Lo que borre en Expedix sigue en esa copia.
- **Exportar respaldo** copia los datos y los documentos en el momento, sin la papelera.
- **Restaurar respaldo** reemplaza los datos de la cuenta abierta por los de una copia. Antes guarda los datos actuales y, si hay un archivo distinto con el mismo nombre, lo conserva como «(anterior)».

> **Estas copias van sin cifrar**, para poder restaurarlas en otro equipo. Tienen datos de sus clientes y, si usa *Mensajes*, sus conversaciones y la llave de su cuenta de chat: guárdelas en un lugar privado.

**Al desinstalar no se borran sus datos.** Si reinstala en el mismo computador, todo vuelve a aparecer. Al **formatear** sí se pierden.

## 8. Preguntas frecuentes

**Olvidé mi contraseña.**
En la pantalla de inicio pulse **Olvidé mi contraseña**, escriba su usuario y el código de recuperación, y elija una contraseña nueva. Sus datos se conservan y el programa le entrega un código nuevo (el anterior deja de servir). **Sin la contraseña ni el código no es posible recuperar los datos**, porque van cifrados; en ese caso solo queda restaurar un respaldo o la copia automática en una cuenta nueva.

**Borré un documento o un expediente por error.**
Abra **Papelera** y pulse **Restaurar**. Si pasaron más de 30 días, búsquelo en la carpeta de la copia automática diaria.

**Varios abogados usamos el mismo computador.**
Cada uno crea su cuenta (en la pantalla de inicio: **Crear otra cuenta**) y desactiva **Recordar sesión en este equipo**. Al terminar, pulse **Cerrar sesión**. Las alertas suenan solo para la cuenta que tenga la sesión abierta.

**No me llegan las notificaciones.**
Revise que **Notificaciones de escritorio** esté activa en **Configuración → Alertas y sistema**, y use **Probar notificación**. Revise también la configuración de Windows (**Inicio → Configuración → Sistema → Notificaciones**): Expedix debe estar permitido y el modo **No molestar** debe estar desactivado.

**Cerré la ventana, ¿sigue avisando?**
Sí, si está activa la opción **Seguir activo en la bandeja al cerrar**. Para salir del todo, haga clic derecho en el ícono junto al reloj → **Salir**.

**El botón de actualizar dice que no se pudo buscar.**
Revise su conexión a internet e intente de nuevo. El resto del programa funciona igual sin conexión.

**Dice que un archivo no ha llegado desde mi otro computador.**
Con *Varios equipos*, los documentos salen del computador que los tiene, que debe estar encendido con Expedix abierto. Si ya no tiene ese computador, abra el archivo y elija **Buscar en este computador**, o restaure un respaldo.

**Formateé el computador, ¿pierdo a mis amigos y mis mensajes?**
No, si restaura un respaldo hecho con la versión 1.22 o posterior. Con *Usar en varios equipos* también vuelven sus amigos y los mensajes de los últimos 30 días. Sin ninguno de los dos, tendría que activar mensajes de nuevo y volver a agregarlos.

**¿Mis datos se envían a algún servidor?**
Solo si usted activa una función de compartir. Sin ellas, Expedix solo consulta GitHub para saber si hay una versión nueva. Si las usa:
- La información se **cifra en su computador** antes de salir, y el servicio que la guarda no tiene las claves para leerla.
- El **portal** publica las etapas, el estado y la nota del expediente que comparta. Los archivos que envía el cliente se borran del servidor cuando Expedix los recibe.
- **Varios equipos**, **Compartir**, **Trabajo en equipo** y **Asociar cuentas** guardan una copia cifrada de los expedientes; los documentos solo pasan por el servidor mientras llegan al otro computador.
- **Mensajes** guarda los mensajes cifrados hasta 30 días. El servidor no puede leer los mensajes, los nombres ni los códigos, pero sí sabe qué cuentas son amigas y a qué hora se escriben.
- La lectura de documentos para organizarlos se hace siempre en su equipo.

---

## 9. Para desarrolladores

### Requisitos
- Windows 10 u 11
- [Node.js](https://nodejs.org) (incluye npm)
- [Git](https://git-scm.com), con acceso al repositorio privado `OpTicXit/Expedix`
- [GitHub CLI](https://cli.github.com) (`gh auth login`), para publicar

### Tecnología
Electron 33 y electron-builder 25, con **JavaScript sin frameworks** y sin bundler. No usa módulos nativos: los datos se guardan en JSON. Las actualizaciones usan [electron-updater](https://github.com/electron-userland/electron-builder/tree/master/packages/electron-updater) con GitHub Releases y el texto de los PDF se lee con pdf.js. Las funciones de compartir usan Supabase, y la página del portal está en Vercel.

### Primeros pasos
```powershell
git clone https://github.com/OpTicXit/Expedix.git
cd Expedix
npm install
npm start
```
Si Electron no arranca después de `npm install`, revise que exista `node_modules\electron\dist\electron.exe`. Con Node 26 la instalación puede dejarlo sin extraer y sin mostrar un error, y `npm rebuild electron` no lo corrige. En ese caso, extraiga a mano el zip de Electron 33.4.11 (queda en `%LOCALAPPDATA%\electron\Cache`) en `node_modules\electron\dist` y cree `node_modules\electron\path.txt` con el texto `electron.exe`.

### Comandos
| Comando | Qué hace |
|---|---|
| `npm start` | Ejecuta la app en modo desarrollo. El botón de actualizar solo funciona en la versión instalada. |
| `npm test` | Corre todas las pruebas: calendario y términos, interfaz, cifrado, portal, sincronización, anexos y respaldos. |
| `npm run dist` | Genera el instalador en `dist\` sin publicarlo. |
| `npm run dist:dir` | Genera la carpeta `dist\win-unpacked` sin instalador, para pruebas rápidas. |
| `npm run publicar` | Genera el instalador y lo **publica como actualización** en GitHub Releases. |

### Estructura
```
main.js                 Proceso principal: datos, IPC, alertas, bandeja, respaldos y actualizaciones
preload.js              Puente seguro window.api entre la interfaz y el proceso principal
mudanza.js              Respaldo comprobado para formatear o cambiar de computador, su restauración y la copia automática por cambios
ventana.js              Recuerda el tamaño y la posición de la ventana
asistente-archivos.js   Reconoce, diagnostica y repara archivos
lector-anexos.js, lotes-anexos.js, buscar-anexos.js   Leer, organizar y encontrar documentos
portal-cripto.js, portal-red.js   Portal del cliente: cifrado y conexión
nube.js                 Varios equipos
equipo.js               Trabajo en equipo
compartir.js            Compartir expedientes
oficina.js              Asociar cuentas
chat.js                 Amigos y mensajes: llaves, cifrado, envío y conversaciones
traslado.js             Pasar expedientes a otra cuenta
navegadores.js          Navegadores instalados, para abrir WhatsApp
renderer/index.html     Esqueleto de la ventana y barra lateral
renderer/app.js         Interfaz: catálogos, vistas, modales y acciones
renderer/styles.css     Estilos (tema claro y oscuro)
renderer/calendario.js  Festivos de Colombia, días hábiles y vacancia judicial
renderer/colores.js     Paletas y temporadas
renderer/mensajes.js    Mensaje del día
renderer/animacion.js   Entrada con el logo y movimiento de las vistas
renderer/organizar.js   Temas y carpetas propuestas para los documentos
renderer/novedades.js   Novedades de cada versión (se muestran tras actualizar y son las notas en GitHub)
renderer/chat.js        Vista Mensajes
renderer/{portal,nube,equipo,compartir,oficina}.js   Qué se comparte en cada función y cómo se combina
portal/                 Página web del cliente y los archivos SQL de Supabase
*.test.js               Pruebas, junto al archivo que prueban
publicar.mjs            Compila y publica una nueva versión en GitHub Releases
assets/                 Logo (logo.svg), íconos y sonidos
build-afterpack.js, build-seticon.mjs   Ponen el logo y la versión en Expedix.exe al compilar
installer.nsi           Solo para compilar desde Linux
docs/, respaldo/        Diseños y planes; guía para retomar el proyecto en otro computador
```
**Supabase:** los archivos de `portal/` se corren en este orden: `supabase.sql`, `supabase-archivos.sql`, `supabase-nube.sql`, `supabase-nube-archivos.sql`, `supabase-equipo.sql`, `supabase-compartir.sql`, `supabase-oficina.sql` y `supabase-chat.sql`.

Las reglas de trabajo del proyecto (seguridad, modelo de datos, migraciones, reglas del negocio) están en el archivo `CLAUDE.md` del repositorio de código.

### Cómo publicar una nueva versión
Los programas instalados se actualizan desde el repositorio público **[OpTicXit/JurisControl-releases](https://github.com/OpTicXit/JurisControl-releases/releases)**. El código fuente sigue privado.

1. Trabaje en una rama (`feat/...` o `fix/...`) y pruebe con `npm start` y `npm test`.
2. Suba el número de versión en `package.json`:
   - `1.0.0 → 1.0.1` para correcciones,
   - `1.0.0 → 1.1.0` para funciones nuevas,
   - `1.0.0 → 2.0.0` para cambios grandes.

   ```powershell
   npm version patch --no-git-tag-version
   ```
   (o `minor` / `major`).
3. **Escriba las novedades** de esa versión al principio de `renderer/novedades.js`: qué hay de nuevo (`nuevo`) y qué se corrigió (`correcciones`), en lenguaje claro para los abogados. Cada usuario las verá en una ventana la primera vez que abra el programa después de actualizar. `npm run publicar` no publica si faltan.
4. Haga el commit, una la rama a `main` y súbala con `git push`.
5. Publique:
   ```powershell
   npm run publicar
   ```
   El script usa la sesión de GitHub que Git tiene guardada en Windows. Si no la encuentra, defina antes `$env:GH_TOKEN = (gh auth token)`. Al terminar, escribe las novedades como notas de la versión en GitHub.
6. En pocas horas, o enseguida si el usuario pulsa **Buscar actualizaciones**, todos los equipos con Expedix instalado reciben la versión nueva, y al reiniciar el programa ven sus novedades.

> Si cambia la estructura de `datos.json`, suba `version` dentro de los datos y agregue una migración en `migrar()` de `main.js` (ver CLAUDE.md). Los usuarios conservan su información al actualizar, así que **nunca rompa datos existentes**.

### Derechos de autor y licencia
Copyright © 2026 **Miguel Ángel Martínez Utria**. Todos los derechos reservados.

Expedix es software propietario. Su uso se rige por la licencia del archivo [LICENSE.txt](LICENSE.txt), que también se muestra al instalar el programa. No se permite copiarlo, distribuirlo, modificarlo ni venderlo sin autorización escrita del titular.
