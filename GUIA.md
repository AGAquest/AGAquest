# Guía para armar el perfil de GitHub

Todo lo de esta carpeta está listo para subir. Los pasos los haces tú en GitHub.

```
perfil-github/
├── README.md                 Presentación del perfil
├── assets/                   Gráficos del README (SVG)
├── foto-perfil-800x800.png   Foto de perfil
├── vistas-previas-repos/     Imagen de vista previa de cada repositorio (PNG 1280×640)
└── GUIA.md                   Esta guía (no hace falta subirla)
```

---

## 1. Crear el repositorio del perfil

GitHub muestra en tu perfil el README de un repositorio especial que se llama **igual que tu usuario**.

1. Entra a <https://github.com/new>.
2. En **Repository name** escribe exactamente `AGAquest`. GitHub mostrará un aviso de que es un repositorio especial.
3. Márcalo como **Public** y crea el repositorio.
4. Sube `README.md` y la carpeta `assets/` completa (con **Add file → Upload files** puedes arrastrar ambos).

El banner y los separadores tienen animación: el rol se escribe solo, los aros giran y hay una línea de escaneo.

## 2. Configurar el perfil

En **Settings → Public profile** (<https://github.com/settings/profile>):

| Campo | Qué poner |
|---|---|
| Foto de perfil | `foto-perfil-800x800.png` |
| Name | Alejandro González Veliz |
| Bio (máx. 160 caracteres) | Ver opciones abajo |
| URL | La dirección de tu portafolio en GitHub Pages |
| Social accounts | Tu LinkedIn |
| Location | Región de Valparaíso, Chile |

**Bio, opción 1** (121 caracteres):
```
Analista Programador · Full stack, móvil, cloud e IA · Python, Django, React, Flutter y AWS · Región de Valparaíso, Chile
```

**Bio, opción 2** (111 caracteres):
```
Analista Programador titulado. Desarrollo software full stack, apps móviles y soluciones cloud con IA aplicada.
```

## 3. Fijar los repositorios

En tu perfil, haz clic en **Customize your pins** y elige, en este orden:

1. El repositorio del portafolio
2. `django-api-gestion`
3. `Organizador-Optimus`
4. `aws-infra-demo`
5. `mvp-cowork`

## 4. Ordenar cada repositorio

En cada repositorio:

- **Descripción, sitio y temas:** haz clic en el engranaje ⚙ junto a **About**.
- **Vista previa:** entra a **Settings → General → Social preview → Edit → Upload an image** y sube el PNG de `vistas-previas-repos/` que tiene el nombre del repositorio. Esa es la imagen que se ve al compartir el enlace en LinkedIn, WhatsApp o Discord.

| Repositorio | Descripción | Website | Topics |
|---|---|---|---|
| Portafolio | Portafolio personal 100 % vectorial hecho con HTML, CSS y JavaScript. | Dirección de GitHub Pages | `portfolio` `html` `css` `javascript` `svg` `github-pages` |
| django-api-gestion | API REST de tickets de soporte con Django REST Framework, desplegada en Render. | `https://django-api-gestion.onrender.com/api/tickets/` | `python` `django` `django-rest-framework` `rest-api` `crud` `render` |
| Organizador-Optimus | App de escritorio para Windows que ordena el PC leyendo el contenido de los documentos. Nunca borra nada. | `https://github.com/AGAquest/Organizador-Optimus/releases/latest` | `python` `tkinter` `desktop-app` `windows` `automation` `pyinstaller` |
| aws-infra-demo | Infraestructura en AWS como código: VPC con subred pública y privada, EC2 y RDS con CloudFormation. | — | `aws` `cloudformation` `vpc` `ec2` `rds` `infrastructure-as-code` |
| mvp-cowork | MVP de reservas de espacios para una feria de emprendimiento. | `https://agaquest.github.io/mvp-cowork/` | `javascript` `tailwindcss` `mvp` `booking` `localstorage` |

## 5. Si el repositorio del portafolio tiene otro nombre

El README y la vista previa del portafolio usan la dirección `agaquest.github.io/Portafolio/`.
Si tu repositorio nuevo se llama distinto, cambia esa dirección en las **dos** líneas de `README.md`
que la contienen (insignias "Portafolio") y usa la vista previa correspondiente.
