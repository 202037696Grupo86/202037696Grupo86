"""Consulta segura de registros del analizador de redes Eastron SDM630."""

POWER_SDM = {
    "0x00": {
        "phase": "L1",
        "data_format": "Float32",
        "alarm_threshold": 250,
    },
    "0x06": {
        "phase": "L1",
        "data_format": "Float32",
        "alarm_threshold": 100,
    },
    "0x46": {
        "phase": "System",
        "data_format": 32,
        "alarm_threshold": "52Hz",
    },
}


def consultar_registro(direccion, intentos_maximos=3):
    """Busca una dirección hexadecimal con control de intentos fallidos."""
    direccion_limpia = direccion.strip()
    intentos = 0

    while intentos < intentos_maximos:
        registro = POWER_SDM.get(direccion_limpia)
        if registro is not None:
            return registro
        intentos += 1
    return None
