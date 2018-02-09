# Aplicación para compartir un comentario en cualquier red social
Esta aplicación va a ser capaz de poder enviar un mensaje a cualquier red social, se detectará y abrirá automáticamente cualquier  aplicación de comunicación  instalada en tu celular para poder enviarlo.

## Primero diseñamos nuestra actividad principal
 En este caso la actividad principal se genera al inicio y siempre se llama **MainActivity**, la pantalla debe quedar como sigue:

***

![principal](https://github.com/daton/curso-android/blob/master/compartir.png)

## Codigo de la MainActivity
Queda como sigue:
```

import android.content.Intent;
import android.support.v7.app.AppCompatActivity;
import android.os.Bundle;
import android.view.View;
import android.widget.EditText;

public class MainActivity extends AppCompatActivity {
EditText textoCuerpo;
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);


        textoCuerpo = (EditText) findViewById(R.id.mensaje);
        findViewById(R.id.compartir).setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                Intent sharingIntent = new Intent(android.content.Intent.ACTION_SEND);
                sharingIntent.setType("text/plain");
                sharingIntent.putExtra(android.content.Intent.EXTRA_TEXT, textoCuerpo.getText().toString());
                startActivity(Intent.createChooser(sharingIntent, "Enviando Mensaje"));
            }
        });
    }
}

```

Ahora agregamos el código de  layout asociado que se llama activity_main
```
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    android:padding="10dp"
    tools:context="compartir.org.unitec.compartir.MainActivity">

    <TextView
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Esta aplicación muestra como hacer uso de otras aplicaciones instaladas en tu celular para enviar un mensaje a traves de ellas"
        app:layout_constraintBottom_toBottomOf="parent"
        app:layout_constraintLeft_toLeftOf="parent"

        app:layout_constraintRight_toRightOf="parent"
        app:layout_constraintTop_toTopOf="parent" />
   <EditText
       android:layout_width="match_parent"
       android:hint="Escribe tu mensaje"
       android:layout_marginTop="40dp"
       android:id="@+id/mensaje"
       android:layout_height="wrap_content" />
    <Button
        android:layout_width="match_parent"
        android:id="@+id/compartir"
        android:layout_marginTop="40dp"
        android:textColor="@color/colorBlanco"
        android:layout_gravity="end"
        android:background="@color/colorAccent"
        android:text="Enviar mensaje"

        android:layout_height="wrap_content" />

</LinearLayout>

```

## Agregamos las actividad seleccionar contacto

A esta actividad le vamos a dar el nombre de **ActividadSeleccionarContacto** y a su layout asociado le daremos el nombre de **seleccionar_contacto**

Codigo de la ActividadSeleccionarContacto
```
import android.content.Intent;
import android.os.Build;
import android.support.annotation.RequiresApi;
import android.support.v7.app.AppCompatActivity;
import android.os.Bundle;
import android.view.LayoutInflater;
import android.view.View;
import android.view.ViewGroup;
import android.widget.AdapterView;
import android.widget.BaseAdapter;
import android.widget.ListAdapter;
import android.widget.ListView;
import android.widget.TextView;

public class ActividadSeleccionarContacto extends AppCompatActivity {


    public static final String ACTION_SELECT_CONTACT
            = "compartir.org.unitec.compartir.intent.action.SELECT_CONTACT";

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.seleccionar_contacto);

        Intent intent = getIntent();
        if (!ACTION_SELECT_CONTACT.equals(intent.getAction())) {
            finish();
            return;
        }
        // Set up the list of contacts
        ListView list = (ListView) findViewById(R.id.lista);
        list.setAdapter(mAdapter);
        list.setOnItemClickListener(mOnItemClickListener);
    }


    private final ListAdapter mAdapter = new BaseAdapter() {
        @Override
        public int getCount() {
            return Contacto.CONTACTOS.length;
        }

        @Override
        public Object getItem(int i) {
            return Contacto.porId(i);
        }

        @Override
        public long getItemId(int i) {
            return i;
        }

        @RequiresApi(api = Build.VERSION_CODES.JELLY_BEAN_MR1)
        @Override
        public View getView(int i, View view, ViewGroup parent) {
            if (view == null) {
                view = LayoutInflater.from(parent.getContext()).inflate(R.layout.contacto, parent,
                        false);
            }
            TextView textView = (TextView) view;
            Contacto contacto = (Contacto) getItem(i);
            EnlazarContacto.bind(contacto, textView);
            return textView;
        }
    };

    private final AdapterView.OnItemClickListener mOnItemClickListener
            = new AdapterView.OnItemClickListener() {
        @Override
        public void onItemClick(AdapterView<?> adapterView, View view, int i, long l) {
            Intent data = new Intent();
            data.putExtra(Contacto.ID, i);
            setResult(RESULT_OK, data);
            finish();
        }
    };
}

```

El Layout asociado seleccionar_contacto
```
<?xml version="1.0" encoding="utf-8"?>
<ListView xmlns:android="http://schemas.android.com/apk/res/android"
    android:id="@+id/lista"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:layout_marginTop="16dp"
    android:clipToPadding="false"
    android:divider="@null"
    android:paddingBottom="4dp"
    android:paddingTop="4dp" />

```

##  Agregamos la actividad enviar mensaje
A esta actividad le vamos a dar el nombre de  ActividadEnviarMensaje y a su layout asociado le llamaremos enviar_mensaje

El codigo de la ActividadEnviarMensaje

```

import android.content.Intent;
import android.os.Build;
import android.support.annotation.RequiresApi;
import android.support.v7.app.AppCompatActivity;
import android.os.Bundle;
import android.view.View;
import android.widget.TextView;
import android.widget.Toast;

public class ActividadEnviarMensaje extends AppCompatActivity {

    /**
     * The text to share.
     */
    private String mCuerpo;

    /**
     * The ID of the contact to share the text with.
     */
    private int miId;

    // View references.
    private TextView textoNombreContacto;
    private TextView textoCuerpoMensaje;

    private static final int PETICION_ID_CONTACTO = 1;
    @RequiresApi(api = Build.VERSION_CODES.JELLY_BEAN_MR1)
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.enviar_mensaje);


        setTitle("Enviando mensaje");
        // View references.
        textoNombreContacto= (TextView) findViewById(R.id.nombre_contacto);
        textoCuerpoMensaje = (TextView) findViewById(R.id.cuerpo_mensaje);
        // Resolve the share Intent.
        boolean resolved = resolverIntent(getIntent());
        if (!resolved) {
            finish();
            return;
        }

        // Bind event handlers.
        findViewById(R.id.enviar).setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                enviar();
            }
        });
        // Set up the UI.
        prepararUi();
        // The contact ID will not be passed on when the user clicks on the app icon rather than any
        // of the Direct Share icons. In this case, we show another dialog for selecting a contact.
        if (miId == Contacto.INVALID_ID) {
            seleccionarContacto();
        }
    }


    @RequiresApi(api = Build.VERSION_CODES.JELLY_BEAN_MR1)
    @Override
    protected void onActivityResult(int requestCode, int resultCode, Intent data) {
        switch (requestCode) {
            case PETICION_ID_CONTACTO:
                if (resultCode == RESULT_OK) {
                    miId = data.getIntExtra(Contacto.ID, Contacto.INVALID_ID);
                }
                // Give up sharing the send_message if the user didn't choose a contact.
                if (miId == Contacto.INVALID_ID) {
                    finish();
                    return;
                }
                prepararUi();
                break;
            default:
                super.onActivityResult(requestCode, resultCode, data);
        }
    }


    private boolean resolverIntent(Intent intent) {
        if (Intent.ACTION_SEND.equals(intent.getAction()) &&
                "text/plain".equals(intent.getType())) {
            mCuerpo = intent.getStringExtra(Intent.EXTRA_TEXT);
            miId = intent.getIntExtra(Contacto.ID, Contacto.INVALID_ID);
            return true;
        }
        return false;
    }


    @RequiresApi(api = Build.VERSION_CODES.JELLY_BEAN_MR1)
    private void prepararUi() {
        if (miId != Contacto.INVALID_ID) {
            Contacto contact = Contacto.porId(miId);
            EnlazarContacto.bind(contact, textoNombreContacto);
        }
        textoCuerpoMensaje.setText(mCuerpo);
    }


    private void seleccionarContacto() {
        Intent intent = new Intent(this, ActividadSeleccionarContacto.class);
        intent.setAction(ActividadSeleccionarContacto.ACTION_SELECT_CONTACT);
        startActivityForResult(intent, PETICION_ID_CONTACTO);
    }

    private void enviar() {
        Toast.makeText(this,
                "Mensaje enviado"+ mCuerpo+ " "+ Contacto.porId(miId).getNombre(),
                Toast.LENGTH_SHORT).show();
        finish();
    }
}

```
El layout asociado enviar_mensaje queda:

```
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical">

    <LinearLayout
        android:layout_width="match_parent"
        android:layout_height="wrap_content"

        android:orientation="horizontal">

        <TextView
            android:layout_width="wrap_content"
            android:layout_height="match_parent"
            android:gravity="center_vertical"
            android:text="Para"
            />

        <TextView
            android:id="@+id/nombre_contacto"
            android:layout_width="0dp"
            android:layout_height="wrap_content"

            android:layout_weight="1"
            android:drawablePadding="16dp"
            android:gravity="center_vertical"

            tools:drawableStart="@mipmap/logo_avatar"
            tools:text="Taro" />

    </LinearLayout>

    <TextView
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"

        android:layout_marginTop="16dp"
        android:gravity="center_vertical"
        android:text="Cuerpo"
 />

    <TextView
        android:id="@+id/cuerpo_mensaje"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"

        android:gravity="top"
        android:hint="Aqui va el cuerpo"
        android:padding="8dp"

        tools:text="Hello, world!" />

    <Button
        android:id="@+id/enviar"

        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_gravity="end"

        android:text="Enviar" />

</LinearLayout>

```

## Agregamos la clase EnlazarContacto

El codigo de EnlazarContacto queda:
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

Despues registramos este servicio antes del cierre de la application en el manifest
```
 <service
            android:name=".ServicioSeleccionarContacto"
            android:label="@string/app_name"
            android:permission="android.permission.BIND_CHOOSER_TARGET_SERVICE">
            <intent-filter>
                <action android:name="android.service.chooser.ChooserTargetService" />
            </intent-filter>
        </service>
```