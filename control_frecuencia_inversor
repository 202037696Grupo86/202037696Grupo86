"""Módulo de sincronización de frecuencia para inversores solares."""

RANGO_MIN_HZ = 59.5
RANGO_MAX_HZ = 60.5


def validar_frecuencia_red(frecuencias_nodo):
    """Valida de forma iterativa si las frecuencias están en el rango seguro."""
    for frecuencia_actual in frecuencias_nodo:
        if not (RANGO_MIN_HZ <= frecuencia_actual <= RANGO_MAX_HZ):
            print("DESFASE DETECTADO EN EL INVERSOR SOLAR")
            return False
    return True


HISTORIAL_FREQ = [60.1, 59.9, 60.0, 59.6, 60.4] * 800
