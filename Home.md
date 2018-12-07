# Monitoreo de Inversores AEG


Bienvenido al proyecto de Inversores AEG. A continuación, se explica los archivos de configuración, los arhivos de seguimiento y el script de monitoreo.

## Archivo de Configuración

El proyecto cuenta con un archivo de configuración de nombre "configuration-aeg.cfg". Este archivo se encuentra almancenado en la Raspbebrry Pi en la dirección /usr/local/***. Este archivo configura los acccesos a influxdb y contiene la configuración de los hilos que se ejecutan para cada inversor. Con este archivo se puede configurar tiempo de muestreo, cantidad de hilos y tiempo de reconexión.

## Archivo de Servicio

Se creó un archivo, el cual se ejecuta al arranque del sistema de la Raspberry Pi. Este archivo se almacena en la dirección /etc/init.d/. Su nombre es "aeg". Este servicio se encarga de ejecutar el archivo py_connect_aeg_v8.py desarrollado hasta el momento. El mismo servicio tiene las siguientes propiedades:

```
sudo service aeg status
sudo service aeg start
sudo service aeg restart
sudo service aeg stop
sudo service aeg force-reload
```

## py_connect_aeg_v8.py

Este archivo de python es el encargado de obtener los datos de cada inversor, realizando la conexión con cada inversor (handhsake), obtener los datos desde las tramas, insertar en base de datos, realizar el seguimiento del script, entre otras tareas. El mismo si se quiere modificar debe configurar el archivo que se encuentra en /usr/local/***. Recordar que el mismo debe tener rutas absolutas (por ejemplo: /home/pi/...) y que al ser modificado se debe ejecutar el reinicio del servicio aeg, como se explicó anteriormente.


Se necesita generar un programa o script que se inicie desde el arranque de la Raspberry Pi y que se ejecute en segundo plano. Esto se debe a que, si el script que monitorea los datos de los inversores deja de funcionar por un corte de energía eléctrica, cuando se inicia la Raspberry Pi nuevamente debe ejecutar este script. Para esto se crea un script que se encargue de iniciar nuestro programa de forma automática