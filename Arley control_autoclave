"""Módulo de control térmico para autoclave con sensor MAX31855."""

TEMP_CRITICA = 130
TEMP_MIN_ESTERILIZACION = 115
TEMP_MAX_ESTERILIZACION = 121


def ejecutar_control_autoclave(temperatura_inicial=100):
    """Simula el ciclo de control térmico con parada por sobretemperatura."""
    sistema_activo = True
    temperatura = temperatura_inicial

    while sistema_activo:
        if temperatura > TEMP_CRITICA:
            print(f"[{temperatura}°C] ALERTA CRÍTICA: Parada de emergencia")
            sistema_activo = False
        elif temperatura < TEMP_MIN_ESTERILIZACION:
            print(f"[{temperatura}°C] Estado: Calentando autoclave")
            temperatura += 4
        elif TEMP_MIN_ESTERILIZACION <= temperatura <= TEMP_MAX_ESTERILIZACION:
            print(f"[{temperatura}°C] Estado: Fase estable de esterilización")
            temperatura += 2
        else:
            print(f"[{temperatura}°C] Estado: Enfriamiento activo")
            temperatura += 5


if __name__ == "__main__":
    ejecutar_control_autoclave()
