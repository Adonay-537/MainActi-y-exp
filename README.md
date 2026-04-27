# MainActi-y-exp

package com.tu_paquete // Asegúrate que tu paquete esté aquí

import android.os.Bundle
import androidx.activity.ComponentActivity
import androidx.activity.compose.setContent
import androidx.lifecycle.viewmodel.compose.viewModel
import androidx.navigation.compose.NavHost
import androidx.navigation.compose.composable
import androidx.navigation.compose.rememberNavController
import com.tu_paquete.ui.screens.MenuScreen
import com.tu_paquete.ui.screens.OrdenScreen
import com.tu_paquete.viewmodel.OrdenViewModel
// Importa tu tema aquí

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent {
            // Tu tema de la app (Material 3) [cite: 39]
            // TuAppTheme { 
                
                // 1. Creamos el mapa
                val navController = rememberNavController()
                
                // 2. Creamos el Cerebro (este se comparte en las dos pantallas)
                val ordenViewModel: OrdenViewModel = viewModel()

                // 3. Definimos las rutas
                NavHost(navController = navController, startDestination = "menu") {
                    composable("menu") {
                        MenuScreen(
                            viewModel = ordenViewModel,
                            onNavigateToOrden = { navController.navigate("orden") }
                        )
                    }
                    composable("orden") {
                        OrdenScreen(
                            viewModel = ordenViewModel,
                            onNavigateBack = { navController.popBackStack() }
                        )
                    }
                }

            // }


            "Buenos días, ingeniero. Para resolver el parcial de OrderUp!, decidí no escribir todo en un solo archivo, sino estructurar el proyecto separando las responsabilidades. Creé tres paquetes principales: model para los datos, viewmodel para la lógica del estado, y ui para las pantallas. Hice esto para que el código sea más ordenado, fácil de leer y cumpla con la rúbrica de arquitectura."

2. Los Datos (El paquete model)
Lo que dices: > "En el paquete model, coloqué exactamente las clases y la lista estática que pedía el anexo del parcial. La única pieza extra que agregué fue un data class llamado ItemOrden.

¿Por qué lo hice? Porque el Producto por sí solo solo tiene el precio y el nombre, pero yo necesitaba una forma de registrar cuántas pupusas de ese mismo tipo estaba pidiendo el cliente. Así que ItemOrden junta el producto con su cantidad."

3. El Cerebro o Estado (El paquete viewmodel)
Lo que dices: > "Para cumplir con el requerimiento más importante, que era mantener el estado de la orden al navegar entre pantallas, utilicé un ViewModel. Adentro, declaré la lista de la orden usando un mutableStateListOf.

¿Por qué usé esto? Porque en Jetpack Compose, el ViewModel permite que la información sobreviva aunque yo cambie de pantalla. Y al usar un estado mutable, cada vez que yo agrego una pupusa, le sumo 1 a la cantidad, o la elimino de la lista, la interfaz gráfica se actualiza automáticamente sin que yo tenga que forzarla."

4. Las Pantallas (El paquete ui)
Lo que dices:

"Para la interfaz, creé dos pantallas principales usando Scaffold para cumplir con Material Design 3.

En el Menú, usé un LazyColumn para listar todo. Para cargar las fotos desde las URLs, implementé la librería Coil, que es el estándar actual. Hice que toda la tarjeta (Card) del producto fuera clickable para que fuera fácil de usar.

En la pantalla de la Orden, recorro la lista del ViewModel. Ahí calculo el subtotal multiplicando el precio por la cantidad, y al fondo calculo el total general.

¿Por qué funciona la navegación? Porque en mi MainActivity usé un NavHost para moverme entre las dos pantallas, y a ambas les pasé exactamente la misma instancia del ViewModel. Así, ambas pantallas ven y modifican la misma 'caja' de datos."

Un consejo extra: Si te preguntan "¿Qué pasa en tu código si toco dos veces la misma pupusa revuelta?", tú respondes con seguridad: "El ViewModel busca el ID de ese producto en la lista; como detecta que ya existe, no crea un elemento nuevo, sino que toma el existente y le suma 1 a su variable de cantidad".
        }
    }
}
