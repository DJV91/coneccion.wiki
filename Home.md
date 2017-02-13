    private String errores;
    private Connection conexion;
    
public void connect(){
        String drivername ="org.postgresql.Driver";
        String url="jdbc:postgresql://127.0.0.1:5432/bd_nombre";
        String usuario ="postgres";
        String clave = "pasword";
        try{
            Class.forName(drivername);
            try{
                conexion = DriverManager.getConnection(url,usuario,clave);
            }catch (SQLException exsql)            {
                errores=exsql.getMessage();            
            }

        }catch (ClassNotFoundException ex){
            errores=ex.toString();
        }
    }


/***********************************************
        public void create() {
        try {
         
        String drivername = "org.postgresql.Driver";
        String url = "jdbc:postgresql://127.0.0.1:5432/bd_nombre";
        String usuario = "postgres";
        String clave = "password";
        try {
            Class.forName(drivername);
            try {
                conexion = DriverManager.getConnection(url, usuario, clave);
            } catch (SQLException exsql) {
                errores = exsql.getMessage();
            }

        } catch (ClassNotFoundException ex) {
            errores = ex.toString();
        }

            PreparedStatement sentencia = conexion.prepareStatement("INSERT INTO tbl_nombre(str_descripcion, nombre) VALUES (?,?)");
            sentencia.setString(1, obj.getDescripcion());
            sentencia.setString(2, obj.getNombre());
            sentencia.executeQuery();
        } catch (SQLException ex) {
            errores = ex.toString();
        }
    }
