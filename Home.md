# Robot Framework Demo

Esta demo busca poner a prueba funcionalidades de Google así como del tecDigital. La idea principal es hacer búsquedas simples y enviar un correo a través del tecDigital a la profesora.

Para la ejecución de esta demostración es necesario descargar:

- [Python3](https://www.python.org/downloads/)
- [Robot framework](https://robotframework.org/?tab=1#getting-started)
- [SeleniumLibrary](https://github.com/robotframework/SeleniumLibrary/#installation)
- [Chrome WebDriver](https://chromedriver.chromium.org/downloads)

Y además crear en el directorio ```/Tests/Resources``` un archivo llamado ```credentials.resource``` con sus respectivas credenciales de la siguiente forma:

      *** Variables ***
      ${email}=       suCorreo@estudiantec.cr
      ${password}=    suContraseña

