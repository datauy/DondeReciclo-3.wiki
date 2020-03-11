## Programas  
* Nombre del Programa
  - title	Elemento del módulo Node
* Nombre corto
  - field_nombre_corto	Texto	Campo de texto
* Mostrar descripción en la App
  - field_mostrar_en_app	Booleano	Casilla de selección única on/off
* Logo del programa
  - field_logo_del_programa	Imagen	Imagen
* Cobertura
  - field_cobertura	Lista (de texto)	Casillas de selección / botones de opciones
* Impulsan
  - field_impulsan	Texto	Campo de texto
* Recibe
  - (descripción)	field_recibe_txt_programa	Texto largo	Área de texto (varias filas)
* ¿Qué no recibe?
  - field__qu_no_recibe_	Texto largo	Área de texto (varias filas)
* Condiciones de recepción
  - field_condiciones_de_recepcion	Texto largo	Área de texto (varias filas)
* Más información
  - field_mas_informacion	Enlace	Enlace
* Contacto
  - field_contacto_programa	Texto	Campo de texto
* Opciones de ruta
  - URL	path	Path module form elements		
* Ciclo de vida de los residuos entregados
  - field_ciclo_de_vida_residuos	Texto largo	Área de texto (varias filas)
* Beneficios sociales y ambientales
  - field_beneficios_sociales_y_amb	Texto largo

## Subprograma  
* Programa asociado
  - field_programa_asociado	Entity Reference	Lista de selección
* Nombre del Subprograma
  - title	Elemento del módulo Node		
* Opciones de ruta URL
  - path	Path module form elements		
* Descripción
  - body	Texto largo y resumen	Área de texto con un resumen
* ID subprograma
  - field_id_subprograma	Número entero	Campo de texto
* Web subprograma
  - field_web_subprograma	Texto	Campo de texto
* Contacto subprograma
  - field_contacto_subprograma	Texto	Campo de texto
* Administradores del Subprograma
  - field_administrador_programa	Entity Reference	Lista de selección
* Recibe
  - field_recibe	Lista (de texto)	Casillas de selección / botones de opciones
* No recibe
  - field_no_recibe	Lista (de texto)

## Centro de Reciclaje  
* ID API
  - title	Elemento del módulo Node
* Subprograma
  - field_subprograma_asociado	Entity Reference	Lista de selección
* Nº dentro del subprograma
  - field_n_dentro_del_subprograma	Número entero	Campo de texto
* Ícono (tipo de contenedor)
  - field_tipo_de_contenedor	Lista (de texto)	Casillas de selección / botones de opciones
* Ubicación
  - field_ubicacion	Geofield	Leaflet.widget
* Departamento
  - field_departamento	Lista (de texto)	Lista de selección
* Localidad
  - field_localidad	Texto	Campo de texto
* Dirección
  - field_direccion	Texto	Campo de texto
* Tipo de local
  - field_tipo_de_local	Lista (de texto)	Casillas de selección / botones de opciones
* Descripción
  - field_descripcion	Texto	Campo de texto
* Abierto a todo publico
  - field_abierto_a_todo_publico	Booleano	Casillas de selección / botones de opciones
* Horario
  - field_horarios	Time Field	Time Field
* Recolección
  - field_recoleccion	Time Field	Time Field
* gid
  - field_gid	Texto	Campo de texto
* ccz
  - field_ccz	Texto	Campo de texto
* cod_imm
  - field_cod_imm	Texto

## Residuos  
* Nombre
  - title	Elemento del módulo Node
* ¿Puntos de recepción?
  - field__puntos_de_recepci_n_	Lista (de texto)	Lista de selección
* Condiciones
  - field_condiciones	Texto largo	Área de texto (varias filas)
* Subprogramas asociados
  - field_subprogramas_asociados	Entity Reference	Casillas de selección / botones de opciones
* Tipo de residuo
  - field_tipo_de_residuo	Lista (de texto)

## Patrocinadores

* Nombre
  - title	Elemento del módulo Node
* Logo
  - field_logo_patrocinador	Imagen	Imagen
* Web
  - field_web_patrocinador	Enlace	Enlace
* Contacto
  - field_contacto_patrocinador	Texto