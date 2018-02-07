# Aplicación para compartir un comentario en cualquier red social
Esta aplicación va a ser capaz de poder enviar un mensaje a cualquier red social, se detectará y abrirá automáticamente cualquier  aplicación de comunicación  instalada en tu celular para poder enviarlo.

## Agregamos las actividad Actividad seleccionar contacto

A esta actividad le vamos a dar el nombre de **ActividadSeleccionarContacto** y a su layout asociado le daremos el nombre de **seleccionar_contacto**

##  Agregamos la actividad enviar mensaje
A esta actividad le vamos a dar el nombre de  ActividadEnviarMensaje y a su layout asociado le llamaremos enviar_mensaje

## Agregamos la imagen de un avatar de contacto
El archivo se agrega en la carpeta mipmap

## Creamos la clase Contacto

Vamos a crear la clase y agregamos en ella el siguiente código:
```
public class Contacto {

    /**
     * Lista de contactos ficticios
     */
    public static final Contacto[] CONTACTOS = {
            new Contacto("Juan"),
            new Contacto("Ana"),
            new Contacto("Pedro"),
            new Contacto("Maria"),

    };


    public static final String ID = "id_contacto";


    public static final int INVALID_ID = -1;


    private final String mNombre;


    public Contacto(String name) {
        mNombre = name;
    }



    public static Contacto porId(int id) {
        return CONTACTOS[id];
    }


    public String getNombre() {
        return mNombre;
    }


    public int getIcon() {
        return R.mipmap.logo_avatar;
    }

}


```
## Creamos la clase para enlazar el contacto
A esta clase le damos el   nombre de EnlazarContacto y copiamos el siguiente código en ella:

```
 @RequiresApi(api = Build.VERSION_CODES.JELLY_BEAN_MR1)
    public static void bind(Contacto contacto, TextView textView) {
        textView.setText(contacto.getNombre());
        textView.setCompoundDrawablesRelativeWithIntrinsicBounds(contacto.getIcon(), 0, 0, 0);
    }

```

