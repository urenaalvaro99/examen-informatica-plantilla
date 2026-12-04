# Planilla del módulo

- **Enlace a Google Sheets (cualquier persona con el enlace puede ver):** [[planilla_1](https://docs.google.com/spreadsheets/d/1SwVrPfx3fqvlrkWtz-1VwYYOXNkkuBg0/edit?gid=2110774268#gid=2110774268)]
- **Archivo subido:** `02-datos/planilla_1_riesgos_transporte.xlsx`

- **Enlace a Google Sheets (cualquier persona con el enlace puede ver):** [[planilla_2](https://docs.google.com/spreadsheets/d/1esOmPc5Qg4lk9SodIMWMqLaes1xdQnl3/edit?gid=717011318#gid=717011318)]
- **Archivo subido:** `02-datos/planilla_2_seguros_transporte.xlsx`

 **Enlace a Google Sheets (cualquier persona con el enlace puede ver):** [[planilla_3](https://docs.google.com/spreadsheets/d/1oCerhmAqt1mxBVPsULYOnBxmRmbxofrC/edit?gid=1293089574#gid=1293089574)]
- **Archivo subido:** `02-datos/planilla_3_marco_regulatorio_ssn.xlsx`



## Hojas incluidas

### 1. Planilla 1 — Riesgos del transporte terrestre internacional
1. `Matriz_Riesgos`: identifica los riesgos del transporte Posadas–Asunción, sus causas, consecuencias, probabilidad, impacto, nivel inherente, nivel residual y medidas preventivas.
2. `Resumen_Graficos`: presenta indicadores y cuatro gráficos para comparar el nivel de riesgo inherente y residual, la cantidad de riesgos por clasificación, la reducción porcentual y el nivel promedio por categoría.
3. `Mapa_Calor`: cuenta los riesgos según la combinación de probabilidad e impacto y los representa en una matriz de calor.
4. `Escalas`: contiene las escalas de probabilidad, impacto y clasificación utilizadas por las fórmulas.

### 2. Planilla 2 — Seguros aplicables al transporte
1. `Comparativa_Seguros`: compara los seguros, riesgos cubiertos, bienes protegidos, responsables de contratación, alcance territorial, exclusiones y conveniencia.
2. `Cobertura_Riesgos`: relaciona los riesgos del transporte con las coberturas posibles y señala cuándo se requiere una cláusula expresa.
3. `Casos_Practicos`: resume situaciones de siniestro, seguros que podrían responder, responsables de la denuncia y documentación necesaria.
4. `Detalle_Casos`: desarrolla los documentos, condiciones y exclusiones correspondientes a cada caso práctico.
5. `Contratacion`: describe modalidades de contratación y factores que pueden influir en el precio de la prima.
6. `Resumen_Graficos`: reúne indicadores y seis gráficos sobre conveniencia de seguros, carácter obligatorio/voluntario, explicitud de coberturas, rol de cada seguro, casos prácticos y factores de la prima.
7. `Escalas`: contiene las escalas de conveniencia y las categorías utilizadas para clasificar los seguros.

### 3. Planilla 3 — Marco regulatorio del seguro en Argentina (SSN)
1. `Normas`: registra normas vinculadas con seguros y transporte internacional, su jurisdicción, año, contenido, aplicación al caso y enlaces oficiales disponibles.
2. `Articulos_Clave`: reúne artículos de las normas citadas y una breve descripción de su contenido.
3. `SSN_Funciones`: organiza las funciones y facultades de supervisión de la Superintendencia de Seguros de la Nación.
4. `Casos_Practicos`: presenta situaciones aplicadas a la empresa, normativa relacionada, organismos, derechos, obligaciones, documentos y medidas preventivas.
5. `Checklist_Poliza`: permite revisar si una póliza contempla aspectos necesarios para el trayecto Argentina–Paraguay. Los estados comienzan como “Pendiente” y deben completarse al revisar una póliza concreta.
6. `Resumen_Graficos`: presenta cuatro gráficos sobre normas por década y jurisdicción, funciones de la SSN, estado del checklist y casos prácticos.

## Fórmulas principales utilizadas

### Planilla 1 — Riesgos
- `=F5*G5`: calcula el nivel de riesgo inherente multiplicando probabilidad por impacto.
- `INDEX` y `MATCH`: asignan la clasificación del riesgo según los umbrales definidos en la hoja `Escalas`.
- `=H5-J5`: calcula la reducción del riesgo en puntos al comparar el nivel inherente con el residual.
- `=IF(H5=0,0,L5/H5)`: calcula el porcentaje de reducción del riesgo.
- `COUNTIF` y `COUNTIFS`: cuentan riesgos por clasificación y por combinación de probabilidad e impacto.

### Planilla 2 — Seguros
- `INDEX` y `MATCH`: convierten el nivel de conveniencia (Muy alta, Alta, Media o Baja) en un puntaje numérico.
- `=IF(ISNUMBER(SEARCH("expresamente",C5)),"Sí","No")`: identifica si la descripción de la cobertura indica que requiere inclusión expresa.
- `COUNTIFS`: cuenta documentos, condiciones y exclusiones por caso práctico.
- `COUNTIF`: cuenta seguros según su carácter, rol y nivel de explicitud.
- `AVERAGE` y `SUM`: calculan promedios y totales en el resumen.

### Planilla 3 — Marco regulatorio y SSN
- `=IF(D5="","",FLOOR(D5,10))`: obtiene la década correspondiente al año de cada norma.
- `COUNTIFS`: cuenta normas por década y jurisdicción.
- `COUNTIF`: cuenta los estados del checklist de póliza.
- `=COUNTIF(D5:D18,"Cumple")/COUNTA(B5:B18)`: calcula la proporción de puntos del checklist marcados como “Cumple”.
- `LEN` y `SUBSTITUTE`: cuentan elementos separados por punto y coma en los casos prácticos.
- `SUM`: totaliza documentos y medidas preventivas.

## Gráfico

### Planilla 1 — Riesgos del transporte
**Qué muestra:** cuatro gráficos que comparan los niveles de riesgo inherente y residual, la cantidad de riesgos por clasificación, la reducción porcentual luego de aplicar medidas y el nivel promedio por categoría. También incluye un mapa de calor de probabilidad e impacto.

### Planilla 2 — Seguros aplicables
**Qué muestra:** seis gráficos que comparan la conveniencia de cada seguro, su carácter obligatorio/voluntario/mixto, los riesgos según el nivel de explicitud de la cobertura, el rol de cada seguro, los documentos/condiciones/exclusiones por caso y los factores que pueden aumentar o reducir la prima.

### Planilla 3 — Marco regulatorio del seguro (SSN)
**Qué muestra:** cuatro gráficos que organizan las normas por década y jurisdicción, las funciones y entidades relacionadas con la SSN, el estado de verificación de la póliza internacional y los documentos, medidas, derechos y obligaciones asociados a los casos prácticos.

---

**Observación:** Las planillas contienen fórmulas y gráficos vinculados a sus hojas de datos. En particular, la matriz de riesgos utiliza valores de probabilidad, impacto y riesgo residual definidos como supuestos de planificación; no deben interpretarse como estadísticas oficiales. El checklist de póliza está pendiente de completar porque no se evaluó una póliza real. Los gráficos se actualizan al modificar los datos de origen y recalcular el archivo en Excel o una aplicación compatible.
