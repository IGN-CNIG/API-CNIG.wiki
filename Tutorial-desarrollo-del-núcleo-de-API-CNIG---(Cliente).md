### ** ! Página en desarrollo**

En esta página vamos a guiar paso por paso cómo comenzar con el desarrollo de la parte cliente de API-CNIG

1./ Creamos un "fork" o bifurcación del repositorio de API-CNIG a nuestro GitHub personal desde: https://github.com/IGN-CNIG/API-CNIG/fork . Si se van a hacer desarrollos de forma activa, es recomendable no marcar la opción de copiar sólo la rama máster. Con este paso, tendremos una copia del repositorio de API-CNIG donde podremos desarrollar.

2./ Realizamos un "clone" del repositorio en la máquina donde se vaya a desarrollar:

```bash
    cd {ruta de la carpeta donde se quiera hacer el clone}
    git clone https://github.com/{nuestro_repositorio}/API-CNIG.git
```

3./ Vamos a la carpeta del proyecto y nos cambiamos a la rama "develop":

```bash
    cd ./API-CNIG
    git checkout develop
    git pull
```

4./ Una vez descargado el repo y estando posicionados en "develop", creamos una rama de trabajo y nos posicionamos en ella, en este caso la vamos a llamar "prueba":

```bash
    git checkout -b prueba
```


5./ instalamos las dependencias del proyecto

```bash
    cd ./api-ign-js
    npm i
```