function crearPedido($usuario_id, $total) {
    $sql = "INSERT INTO pedidos (usuario_id, total, estado)
            VALUES ('$usuario_id', '$total', 'pendiente')";
    return mysqli_query($conexion, $sql);
}
