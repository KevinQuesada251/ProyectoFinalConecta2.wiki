# 1.  Requisitos 

- Cuenta Cloudinary activa  
- Cloud name disponible (ejemplo: `doaeh7hcj`)  
- Upload preset en modo unsigned (no firmado) creado en Cloudinary (nombre sugerido: `usuario`)  
- Carpeta assets en el proyecto, destinada a recursos gráficos  


``Proyecto Hack\ProyectoFinalConecta2\FrontEnd\conecta2-front\src\components\ModalPerfilUsuario.jsx``

- Tomar el archivo e.target.files[0]

- se agrega en un form data 


- Hace un post a: 

[Api de Cloudinary](https://api.cloudinary.com/v1_1/<cloud_name>/image/upload)

- Cloudinary responde con JSON; tomas secure_url (URL pública https).

- Guardas esa URL en tu estado (image o banner) y (si lo requieres) en localStorage.

- Al confirmar, envías ambas URLs a tu backend con PatchUser.



```

const subirImagen = async (e)=>{            
              const files = e.target.files            
              const data = new FormData()            
              data.append('file', files[0])           
              data.append('upload_preset',preset_name)  
      
              try { 
                  const response = await fetch(https://api.cloudinary.com/v1_1/${cloud_name}/image/upload, {
                      method: 'POST',
                      body: data
                  });
      
                  const file = await response.json();    
                  setImage(file.secure_url);
                  localStorage.setItem('imagen', file.secure_url)
              } catch (error) {
                  console.error('Error uploading image:', error);
                  setLoading(false);
              }
      
          }
















