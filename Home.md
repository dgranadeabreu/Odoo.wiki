**WEBsite para odoo**

Crear un pequeño modulo academy y linkearlo a una pagina web

Para hacer el website primero tenemos que preparar un modulo propio donde localizarlo,para eso se lanza este comando
./odoo.py scaffold Academy my-modules

lo cual crea un directorio my_modulo con un modulo llamado academy dentro de el.
despues de esto lanzas el .start de la carpeta de odoo y esperas unos segundos,tras lo cual entras a un navegador y te dirijes al puerto que utiliza odoo para funcionar (en clase es el 8069 pero en mi PC es el 5432)vas a settings---->modules---->local modules,buscas el modulo academy y lo instalas.

Ahora es necesario instalar un controlador para poder relacionar el modulo que creaste con un navegador web,por lo que se introduce,dentro de la carpeta __init__.py este codigo:

from openerp import http

class Academy(http.Controller):
    @http.route('/academy/academy/', auth='public')
    def index(self, **kw):
        return "Hello, world"

  
ahora es necesario parar el servidor de odoo mediante el archivo .stop de la carpeta odoo y volver a iniciarlo con el .start.Tras esto entras al odoo,vas al modulo academy recien instalado anteriormente, le das a actualizar entras al localhost/5432/academy/academy y aparecera por pantalla HELLO WORLD

**Generar un template**

Para paliar el problema del html en python odoo suele utilizar los templates, pseudodocumentos.para ello situo en _openerp_.py  y modifico el contenido de :

academy/controllers.py

class Academy(http.Controller):
    @http.route('/academy/academy/', auth='public')
    def index(self, **kw):
        return http.request.render('academy.index', {
            'teachers': ["Daid", "Mola ", "Un Huevo"],
        })

y de academy/templates.xml

<openerp>
    <data>
        <template id="index">
            <title>Academy</title>
            <t t-foreach="teachers" t-as="teacher">
              <p><t t-esc="teacher"/></p>
            </t>
        </template>

En el primero se le da una clase en python que contienene una ruta http,la de nuestro modulo,un metodo llamado index,alque se le pasan **parametros y que muestra un diccionario que contiene la frase david  mola  un huevo.
El siguiente es una plantilla xml para poder mostrar por un navegador los datos de la funcion anteriormente explicada.


**Crear un Tema en Odoo**

Para poder crear el tema en odoo hay que cambiar la ruta y el comando con respecto al que nos aparecia en el manual,para que funcione correctamente es este:

   cd runtime

   cd python

   python-oe.exe ..\..\source\odoo.py scaffold -t theme "Dummy Theme" ..\..\source\addons

Esto nos crea un archivo llamado dummy en la carpeta addons del odoo,con una estructura de carpetas ya creada por defecto para un tema odoo, que basicamente consta de una carpeta static donde se guardan las hojas de estilo con el css para la pagina y una views donde se guardan los xml.
el siguiente paso es modificar el archivo pages.xml situado dentro de la carpeta views del recien creado tema,y añadir este codigo

<data>
<template id="website.hello" name="Homepage" page="True">
    <t t-call="website.layout">
        <div id="wrap" class="oe_structure oe_empty">
        </div>
    </t>
</template>
<data>

y despues comentar options.xml y snippets.xm l en el archivo  __openerp__.py.

Acto segido,sera necesario parar y volver a lanzar el servidor odoo con el .stop y .start de la carpeta principal ,entrar en el apartado settings y actualizar denuevo nuestro modulo,tras lo cual se pondra entrar al nuevo tema entrando en localhost/5432/page/hello
de momento en la pagina solo se muestra el hello world,para añadir contenido a la pagina se le va a añadir:

template id="website.hello" name="Homepage" page="True">

    t t-call="website.layout">

        div id="wrap" class="oe_structure oe_empty">

            section>

                div class="container">

                    div class="row">

                        h1>This is Your Content</h1>

                        p>Isn't amazing to edit everything inline?</p>

                        <hr/>

                    </div>

                </div>

            </section>

        </div>

    </t>

/<template>


irá en la zona del section del modulo

**Creacion de Modulos**

Para la creacion de modulos odoo tiene un comando interno que creara una carpeta en la ruta de odoo con unos ficheros.py predefinidos (aunque vacios) donde se puede comenzar a programar un nuevo modulo,el comando seria:

./odoo.py scaffold pruebaDavidModulo addons

lo cual crea un directorio o en este caso lo situa en la carpeta addonscon un modulo llamado pruebaDavidModulo dentro de el.

tras esto hay que modificar el manifest del modulo que acabamos de crear ,modificando estos archivos con estas lineas:

openacademy/__openerp__.py

{
    'name': "Open Academy",
    'summary': """Manage trainings""",
    'description': """
        Open Academy module for managing trainings:
            - training courses
            - training sessions
            - attendees registration
    """,
    'author': "Your Company",
    'website': "http://www.yourcompany.com",
    'category': 'Test',
    'version': '0.1',
    'depends': ['base'],
      'data': [
        # 'security/ir.model.access.csv',
        'templates.xml',
    ],
     'demo': [
        'demo.xml',
    ],
}

openacademy/__init__.py


from . import controllers

from . import models

openacademy/controllers.py


from openerp import http

 class Openacademy(http.Controller):

     @http.route('/openacademy/openacademy/', auth='public')

     def index(self, **kw):

         return "Hello, world"

     @http.route('/openacademy/openacademy/objects/', auth='public')

     def list(self, **kw):

        return http.request.render('openacademy.listing',
 {
            'root': '/openacademy/openacademy',
            'objects': http.request.env['openacademy.openacademy'].search([]),
        })

     @http.route('/openacademy/openacademy/objects/<model("openacademy.openacademy"):obj>/', auth='public')
     def object(self, obj, **kw):
         return http.request.render('openacademy.object', {
             'object': obj
         })

openacademy/demo.xml

<openerp>

    <data>
       
          <record id="object0" model="openacademy.openacademy"> 

            <field name="name">Object 0</field> -->

          </record> 
        
           <record id="object1" model="openacademy.openacademy">
 
             <field name="name">Object 1</field> -->

          </record> 
        
          <record id="object2" model="openacademy.openacademy"> 

            <field name="name">Object 2</field>

          </record> 
        
          <record id="object3" model="openacademy.openacademy"> 

            <field name="name">Object 3</field> 

           </record> -->
      
         <record id="object4" model="openacademy.openacademy"> 

            <field name="name">Object 4</field>

         </record> 
        
    </data>
</openerp>

openacademy/models.py

from openerp import models, fields, api

 class openacademy(models.Model):

  _name = 'openacademy.openacademy'

     name = fields.Char()

openacademy/security/ir.model.access.csv

id,name,model_id/id,group_id/id,perm_read,perm_write,perm_create,perm_unlink
access_openacademy_openacademy,openacademy.openacademy,model_openacademy_openacademy,,1,0,0,0

openacademy/templates.xml

<openerp>
    <data>

         <template id="listing"> 

        <ul> 

          <li t-foreach="objects" t-as="object"> 

             <a t-attf-href="{{ root }}/objects/{{ object.id }}"> 

               <t t-esc="object.display_name"/>

              </a> 

            </li> 

          </ul> 

         </template> 

         <template id="object"> 

          <h1><t t-esc="object.display_name"/></h1> 

           <dl> 

             <t t-foreach="object._fields" t-as="field"> 

               <dt><t t-esc="field"/></dt> 

              <dd><t t-esc="object[field]"/></dd> 

            </t> 

           </dl> 

         </template>
    </data>
</openerp>


