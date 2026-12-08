.. note:: 

    ¡Hola! Bienvenido a la comunidad de entusiastas de SunFounder Raspberry Pi, Arduino y ESP32 en Facebook. Explora más a fondo Raspberry Pi, Arduino y ESP32 junto con otros apasionados.

    **¿Por qué unirse?**

    - **Soporte experto**: Resuelve problemas postventa y desafíos técnicos con ayuda de nuestra comunidad y equipo.
    - **Aprende y comparte**: Intercambia consejos y tutoriales para mejorar tus habilidades.
    - **Acceso exclusivo**: Obtén acceso anticipado a anuncios de nuevos productos y adelantos exclusivos.
    - **Descuentos especiales**: Disfruta de descuentos exclusivos en nuestros productos más recientes.
    - **Promociones y sorteos festivos**: Participa en sorteos y promociones especiales.

    👉 ¿Listo para explorar y crear con nosotros? Haz clic en [|link_sf_facebook|] y únete hoy mismo.

15. Seguimiento de Línea con Orientación Fija
================================================

En este proyecto, se explorará un tipo diferente de modo de seguimiento de línea: el movimiento del trazador con brújula.

El resultado experimental es casi el mismo que en :ref:`ar_line_track`, sin embargo, la cabeza del Zeus Car siempre apunta en una dirección fija; en el proyecto anterior, cambiaba según la dirección de la línea.

.. raw:: html

   <video loop autoplay muted style = "max-width:80%">
      <source src="../_static/video/drift_based_line_following.mp4"  type="video/mp4">
      Your browser does not support the video tag.
   </video>

.. raw:: html
    
    <br/> <br/> 

**¿Cómo hacerlo?**

#. La ESP32-CAM y la placa Arduino comparten los mismos pines RX (recepción) y TX (transmisión). Por lo tanto, antes de cargar el código, debes desconectar la ESP32-CAM para evitar conflictos o posibles problemas.

    .. image:: img/unplug_cam.png
        :width: 400
        :align: center

#. Abre el archivo ``15_line_track_field_centric.ino`` en la ruta ``zeus-car-main\examples\15_line_track_field_centric``.

#. Una vez que el código se haya cargado correctamente, desliza el interruptor de encendido a la posición ON para iniciar el Zeus Car.


#. A continuación, el Zeus Car se moverá siguiendo la línea, pero con su cabeza siempre orientada en una única dirección. Si tu Zeus Car se desvía de la línea, es posible que necesites recalibrar el :ref:`ar_grayscale` o reducir su velocidad.
