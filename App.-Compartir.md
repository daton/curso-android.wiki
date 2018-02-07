# Aplicación para compartir un comentario en cualquier red social
Esta aplicación va a ser capaz de poder enviar un mensaje a cualquier red social, se detectará y abrirá automáticamente cualquier  aplicación de comunicación  instalada en tu celular para poder enviarlo.

## Primero diseñamos nuestra actividad principal
 En este caso la actividad principal se genera al inicio y siempre se llama **MainActivity**, la pantalla debe quedar como sigue:

***

![principal](https://github.com/daton/curso-android/blob/master/compartir.png)

## Agregamos las actividad seleccionar contacto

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


    public Contacto(String nombre) {
        mNombre = nombre;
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

import android.os.Build;
import android.support.annotation.RequiresApi;
import android.widget.TextView;

/**
 * Created by campitos on 2/7/18.
 */

public class EnlazarContacto {

    @RequiresApi(api = Build.VERSION_CODES.JELLY_BEAN_MR1)
    public static void bind(Contacto contacto, TextView textView) {
        textView.setText(contacto.getNombre());
        textView.setCompoundDrawablesRelativeWithIntrinsicBounds(contacto.getIcon(), 0, 0, 0);
    }
}


```

## Generamos la clase para establecer el servicio de selección y envío
Creamos esta clase usndo el  nombre **ServicioSeleccionarContacto** y agregamos el siguiente código:


```
import android.content.ComponentName;
import android.content.IntentFilter;
import android.graphics.drawable.Icon;
import android.os.Build;
import android.os.Bundle;
import android.service.chooser.ChooserTarget;
import android.service.chooser.ChooserTargetService;
import android.support.annotation.RequiresApi;

import java.util.ArrayList;
import java.util.List;

/**
 * Created by campitos on 2/7/18.
 */

@RequiresApi(api = Build.VERSION_CODES.M)
public class ServicioSeleccionarContacto extends ChooserTargetService {

    @RequiresApi(api = Build.VERSION_CODES.M)
    @Override
    public List<ChooserTarget> onGetChooserTargets(ComponentName targetActivityName,
                                                   IntentFilter matchedFilter) {
        ComponentName nombreComponente = new ComponentName(getPackageName(),
                ActividadEnviarMensaje.class.getCanonicalName());
     
        ArrayList<ChooserTarget> targets = new ArrayList<>();
        for (int i = 0; i < Contacto.CONTACTOS.length; ++i) {
            Contacto contact = Contacto.porId(i);
            Bundle extras = new Bundle();
            extras.putInt(Contacto.ID, i);
            targets.add(new ChooserTarget(contact.getNombre(), Icon.createWithResource(this, contact.getIcon()), 0.5f, nombreComponente, extras));
        }
        return targets;
    }
}

```