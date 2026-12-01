# licitaciones

Consulta desde el terminal las licitaciones que se publican en la Plataforma de
Contratación del Sector Público. Sin claves, sin registro y sin dependencias.

Sirve para ver qué se ha publicado en las últimas horas, para buscar por órgano,
importe, tipo de contrato o código CPV, y para sacar la ficha de una licitación
con su plazo, su presupuesto y, si ya se resolvió, quién se la llevó.

## De dónde salen los datos

Del feed ATOM de la plataforma:

```
https://contrataciondelestado.es/sindicacion/sindicacion_643/licitacionesPerfilesContratanteCompleto3.atom
```

Es un fichero de sindicación, el mismo que usan los lectores de noticias, y trae
lo publicado en las últimas horas con la ficha completa de cada licitación
dentro. Cada entrada lleva el XML del expediente: importes, plazo, CPV, órgano,
adjudicatario y enlace al detalle en la web.

Tres cosas que conviene saber:

- La primera página son unas 180 licitaciones de las últimas horas. Para ir más
  atrás hay que seguir el enlace `next` del propio feed, y cada página pesa
  entre 5 y 17 MB y tarda medio minuto. Por eso `--paginas` viene en 1: pedir
  tres páginas son casi dos minutos y unos 30 MB.
- La plataforma tiene un cortafuegos que rechaza peticiones si se abusa. Cuando
  pasa, el CLI lo dice y no insiste; hay que esperar unos minutos.
- El servidor no envía la cadena de certificados completa, así que el certificado
  no se puede verificar. El CLI no lo comprueba, y por eso solo lee datos
  públicos y no envía nada.

Para no castigar al servidor ni hacerte esperar, el CLI guarda cada página en
`~/.cache/licitaciones` y la reutiliza durante 10 minutos. Con `--sin-cache` se
vuelve a descargar.

## Requisitos

- Python 3.9 o superior. Usa solo la biblioteca estándar.
- Conexión a internet.

## Instalación

```sh
git clone https://github.com/paoloacx/licitaciones-cli.git
cd licitaciones-cli
./licitaciones --help
```

Para tenerlo en el PATH:

```sh
cp licitaciones ~/.local/bin/licitaciones
chmod +x ~/.local/bin/licitaciones
```

## Comandos

Todas aceptan `--json`, `--csv`, `--limite`, `--paginas` y `--sin-cache`.

### `licitaciones ultimas`

Lo último publicado, de lo más reciente a lo más antiguo.

```sh
$ licitaciones ultimas --limite 5
página 1: 183 licitaciones (2026-11-30 15:58 → 2026-11-30 20:07)
183 licitaciones · 88.001.336,98 € de importe estimado (sin IVA)
mostrando 5 de 183
fecha             id                 importe  estado  plazo       tipo  órgano                              título
2026-11-30 20:07  3038056Y         10.029,15  RES                 2     Alcaldía del Ayuntamiento de Xiri…  Redacción de proyecto, dirección facultativa, coordinación de…
2026-11-30 20:06  SC 71/2026       29.329,26  EV      2026-10-26  2     Alcaldia del Ayuntamiento de San …  Servicio de mantenimiento preventivo y correctivo de las puer…
2026-11-30 20:04  SC 108/2026      15.344,00  EV      2026-11-20  1     Alcaldia del Ayuntamiento de San …  Suministro de materiales de carpintería de madera, para la ej…
2026-11-30 20:03  CON21-2026/0321   2.160,00  ADJ     2026-11-12  2     Junta de Gobierno del Ayuntamient…  Conexión remota y mantenimiento del equipo de proyección cine…
2026-11-30 20:02  SC 74/2026       28.100,63  EV      2026-11-19  1     Alcaldia del Ayuntamiento de San …  Suministro de material de albañilería, revestimientos, cubier…
```

Los filtros se pueden combinar:

| Opción | Para qué |
|---|---|
| `--estado CODIGO` | estado de la licitación: `PUB`, `ADJ`, `RES`, `EV`, `PRE`, `ANUL` o su nombre |
| `--tipo CODIGO` | tipo de contrato: `1` suministros, `2` servicios, `3` obras o su nombre |
| `--min-importe` / `--max-importe` | importe estimado, sin IVA |
| `--cpv PREFIJO` | código CPV, completo o por delante (`45` es construcción) |
| `--organo TEXTO` | órgano de contratación |
| `--lugar TEXTO` | lugar de ejecución |
| `--abiertas` | solo las que tienen el plazo de presentación abierto |
| `--orden fecha\|importe` | por fecha, lo más reciente primero, o por importe |

```sh
$ licitaciones ultimas --abiertas --tipo obras --min-importe 100000 --limite 5
página 1: 183 licitaciones (2026-11-30 15:58 → 2026-11-30 20:07)
8 licitaciones · 5.473.808,93 € de importe estimado (sin IVA)
mostrando 5 de 8
fecha             id             importe  estado  plazo       tipo  órgano                              título
2026-11-30 20:01  SC 70/2026  393.727,91  PUB     2026-12-01  3     Alcaldia del Ayuntamiento de San …  Obras del Proyecto de rehabilitación parcial de la capilla de…
2026-11-30 19:07  5970/2026   322.961,64  PUB     2026-12-20  3     Diputación Provincial de Zamora     Renovacion de pavimentos interiores y exteriores en el Colegi…
2026-11-30 18:51  1708/2026   304.298,45  PUB     2026-12-21  3     Alcaldía del Ayuntamiento de Cervo  Reforma da contorna do Museo Provincial do Mar
2026-11-30 18:45  50085/2026  444.766,69  PUB     2026-12-21  3     Alcaldía del Ayuntamiento de Alge…  Actuaciones necesarias para mejora de la accesibilidad en el …
2026-11-30 18:43  1323/2026   186.860,82  PUB     2026-12-21  3     Alcaldía del Ayuntamiento de Cervo  Mellora da rede viaria en lugar do Seixo, en Castelo.
```

### `licitaciones buscar TEXTO`

Atajo de `ultimas` con búsqueda en el título y en el órgano, sin distinguir
mayúsculas ni acentos.

```sh
$ licitaciones buscar limpieza --limite 5
página 1: 183 licitaciones (2026-11-30 15:58 → 2026-11-30 20:07)
9 licitaciones · 9.632.442,24 € de importe estimado (sin IVA)
mostrando 5 de 9
fecha             id                    importe  estado  plazo       tipo  órgano                              título
2026-11-30 19:20  CON21-2023/0243  6.130.698,30  RES     2024-01-02  2     Junta de Gobierno del Ayuntamient…  Servicio de limpieza de los Centros dependientes de la Unidad…
2026-11-30 18:52  327/2026            41.573,92  RES     2026-09-28  2     Dirección del Organismo Estatal I…  Servicio de limpieza del local ocupado por la Inspección Prov…
2026-11-30 18:07  PASA 4/2026         27.400,00  EV      2026-11-25  2     Dirección Provincial del Servicio…  Servicios de control de plagas y de limpieza e higienización …
2026-11-30 18:01  1143/26/STU         99.850,58  ADJ     2026-11-16  2     Presidencia de la Diputación Prov…  Servicios de montaje y mantenimiento de las infraestructuras,…
2026-11-30 16:40  105/2026b          475.766,50  PRE     2027-01-11  2     Presidencia de la Mancomunidad de…  Recogida de residuos sólidos urbanos y transporte al CTR de G…
```

### `licitaciones detalle ID`

La ficha completa: importes con y sin IVA, plazo, CPV, procedimiento,
adjudicatario y enlace a la web.

```sh
$ licitaciones detalle 3038056Y
página 1: 183 licitaciones (2026-11-30 15:58 → 2026-11-30 20:07)
Licitación          3038056Y
Título              Redacción de proyecto, dirección facultativa, coordinación de seguridad: Adecuación de parcela frente polideportivo R. Sáez (CB13)
Órgano              Alcaldía del Ayuntamiento de Xirivella
NIF                 P4611200I
Ciudad              Xirivella
Lugar de ejecución  Valencia/València
Estado              Resuelta (RES)
Tipo                Servicios (2)
Procedimiento       Abierto (1)
CPV                 71300000
Importe sin IVA     10.029,15
Importe con IVA     12.135,27
Plazo               —
Adjudicatario       CONSULTORA VALENCIANA D´ENGINYERIA, S.L.
Importe adjudicado  12.135,27
Actualizado         2026-11-30 20:07
Enlace              https://contrataciondelestado.es/wps/poc?uri=deeplink:detalle_licitacion&idEvl=6bVvRutrCMnI8aL3PRS10Q%3D%3D
```

El id es el de la licitación, tal cual sale en las listas, y va entre comillas
cuando lleva espacios. El de los ejemplos es de una que estaba publicada cuando
se escribió esto: usa el que te salga a ti.

## `--json` y `--csv`

Escriben solo los datos; los avisos van por la salida de error.

```sh
$ licitaciones ultimas --abiertas --json --limite 2
página 1: 183 licitaciones (2026-11-30 15:58 → 2026-11-30 20:07)
36 licitaciones · 23.014.385,32 € de importe estimado (sin IVA)
mostrando 2 de 36
[
  {
    "fecha": "2026-11-30 20:01",
    "id": "SC 70/2026",
    "importe": 393727.91,
    "estado": "PUB",
    "plazo": "2026-12-01",
    "tipo": "3",
    "organo": "Alcaldia del Ayuntamiento de San Fernando",
    "titulo": "Obras del Proyecto de rehabilitación parcial de la capilla del Convento de las Capuchinas."
  },
  {
    "fecha": "2026-11-30 19:55",
    "id": "2026/00088S",
    "importe": 139302.52,
    "estado": "PUB",
    "plazo": "2026-12-15",
    "tipo": "2",
    "organo": "Dirección Gerente del Centro de Recuperación de Personas con Discapacidad Física (IMSERSO) Cádiz",
    "titulo": "La presente licitación tiene por objeto la contratación con una Empresa externa en los diferentes lotes en los que se divide el contrato para ejecutar varios mantenimientos en las instalaciones del CRMF Imserso San Fernando, de acuerdo con el Pliego de Prescripciones Técnicas."
  }
]
```

```sh
$ licitaciones buscar obra --csv --limite 5
página 1: 183 licitaciones (2026-11-30 15:58 → 2026-11-30 20:07)
28 licitaciones · 32.200.738,59 € de importe estimado (sin IVA)
mostrando 5 de 28
fecha,id,importe,estado,plazo,tipo,organo,titulo
2026-11-30 20:01,SC 70/2026,393727.91,PUB,2026-12-01,3,Alcaldia del Ayuntamiento de San Fernando,Obras del Proyecto de rehabilitación parcial de la capilla del Convento de las Capuchinas.
2026-11-30 19:47,2026/3764,188301.89,EV,2026-11-17,2,Alcaldía del Ayuntamiento de Loja,"Contrato de servicios para la redacción de los proyectos de ejecución, dirección de obras y coordinación de seguridad y salud para las obras de reparación de infraestructuras urbanas en el Municipio de Loja. Contrato financiado con cargo a las ayudas de la AGE, a través del MPT, previstas en el art. 7 del RD-Ley 5/2026, de 17 de febrero. Financiación prevista 227.845,29 euros."
2026-11-30 18:58,1/FDEDI3/26-27/2026/S/068,2152.4,EV,2026-09-14,2,Área de Fomento de la Diputación Provincial de Badajoz,Contratación por lotes de redacción de estudios geotécnicos: redacción de estudio geotécnico para las obras de construcción de Bubble La Serena alojamiento turístico en Cabeza del Buey y redacción de estudio geotécnico para obras de restaurante bioclimático en Castuera. Cofinanciado al 85% por FEDER a través del Programa Plurirregional de España 2021-27.
2026-11-30 18:45,2782166W,2244.81,RES,,2,Alcaldía del Ayuntamiento de Xirivella,Coordinación de seguridad y salud en obra de implantación de pasos Inteligentes y señalización luminosa en entornos escolares (CB9)
2026-11-30 18:30,2792300W,3549.59,RES,,2,Alcaldía del Ayuntamiento de Xirivella,"Redacción de proyecto, dirección facultativa, coordinación de seguridad de las obras de las obras de asfaltado en Xirivella 2026"
```

En las listas las columnas son `fecha, id, importe, estado, plazo, tipo, organo,
titulo`; en la ficha, todas las del expediente, con `importe_adjudicado` y
`adjudicatario` cuando los hay. El importe va sin IVA y con punto decimal en el
CSV.

## Códigos de salida

| Código | Significado |
|---|---|
| 0 | hay datos |
| 1 | la consulta se hizo bien pero no hay ninguna licitación que encaje |
| 2 | error de uso, de red o rechazo del cortafuegos |

## Ejemplos con otras herramientas

```sh
# las cinco licitaciones abiertas con más presupuesto
licitaciones ultimas --abiertas --orden importe --json --limite 5 \
  | jq -r '.[] | "\(.importe)  \(.organo)  \(.titulo)"'

# cuánto suman las obras publicadas en la última página
licitaciones ultimas --tipo obras --json | jq '[.[].importe] | add'
```

## Licencia

MIT. Ver [LICENSE](LICENSE).
