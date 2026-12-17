"""
Simulador de Viga Rectangular Simplemente Apoyada (Sistema Internacional)
Grupo 11: Suarez Sanabria, Juan David; Vaca Lopez, Esteban Jose;
          Wilches Salas, Juan Diego.

Python estandar: sin librerias externas y sin try/except.
Carga puntual P en el centro de una viga apoyada en sus extremos.
"""

# ---------------------------------------------------------------
# Ecuaciones
# ---------------------------------------------------------------

def calcular_inercia(b, h):
    """I = b*h^3/12 [m^4]. Devuelve 0.0 si b <= 0 o h <= 0."""
    if b <= 0 or h <= 0:
        return 0.0
    return (b * h ** 3) / 12.0


def calcular_deflexion(P, L, E, I):
    """delta = P*L^3 / (48*E*I) [m]. Devuelve 0.0 si 48*E*I == 0."""
    denominador = 48.0 * E * I
    if denominador == 0:
        return 0.0
    return (P * L ** 3) / denominador


def calcular_esfuerzo(P, L, h, I):
    """sigma = M_max*c / I [Pa], con M_max = P*L/4 y c = h/2."""
    if I == 0:
        return 0.0
    momento_max = (P * L) / 4.0
    c = h / 2.0
    return (momento_max * c) / I


def calcular_masa(b, h, L, rho):
    """m = rho*b*h*L [kg]. Devuelve 0.0 si algun dato es <= 0."""
    if b <= 0 or h <= 0 or L <= 0 or rho <= 0:
        return 0.0
    return rho * b * h * L


def evaluar_estado(delta, delta_adm, sigma, sigma_adm, masa, m_max):
    """Devuelve "SI" si cumple deflexion, esfuerzo y masa; si no, "NO"."""
    if delta <= delta_adm and sigma <= sigma_adm and masa <= m_max:
        return "SI"
    return "NO"


# ---------------------------------------------------------------
# Simulacion
# ---------------------------------------------------------------

def simular_viga(P, L, E, rho, sigma_adm, b, h0, dh, masa_max, max_pasos):
    """
    Aumenta h desde h0 sumando dh en cada paso, hasta max_pasos o hasta que
    la masa supere masa_max.

    Devuelve (pasos_ejecutados, mejor_h, mejor_delta, hay_apta,
              delta_min, delta_max, delta_final, paso_parada)
    """
    delta_adm = L / 360.0
    pasos_ejecutados = 0
    mejor_h = 0.0
    mejor_delta = 0.0
    hay_apta = False
    delta_min = 0.0
    delta_max = 0.0
    delta_final = 0.0
    paso_parada = max_pasos

    print("\n--- Simulacion ---")
    print("Deflexion permitida (L/360): " + str(delta_adm) + " m")
    print("Paso |    h [m]   |  delta [m]  | sigma [Pa]  | masa [kg] | Apta")

    for paso in range(1, max_pasos + 1):
        h = h0 + (paso - 1) * dh
        masa = calcular_masa(b, h, L, rho)

        if masa > masa_max:
            print("Simulacion detenida en el paso " + str(paso) +
                  ": la masa (" + format(masa, ".3f") +
                  " kg) supera masa_max (" + format(masa_max, ".3f") + " kg).")
            paso_parada = paso
            break

        I = calcular_inercia(b, h)
        delta = calcular_deflexion(P, L, E, I)
        sigma = calcular_esfuerzo(P, L, h, I)
        estado = evaluar_estado(delta, delta_adm, sigma, sigma_adm, masa, masa_max)

        print(format(paso, "4d") + " | " + format(h, ".5f") + " | " +
              format(delta, ".4e") + " | " + format(sigma, ".4e") + " | " +
              format(masa, "9.3f") + " | " + estado)

        pasos_ejecutados = pasos_ejecutados + 1
        if pasos_ejecutados == 1:
            delta_min = delta
            delta_max = delta
        else:
            if delta < delta_min:
                delta_min = delta
            if delta > delta_max:
                delta_max = delta
        delta_final = delta

        if estado == "SI":
            if (not hay_apta) or delta < mejor_delta:
                hay_apta = True
                mejor_delta = delta
                mejor_h = h

    if pasos_ejecutados == 0:
        print("Aviso: no se completo ningun paso de la simulacion.")

    return (pasos_ejecutados, mejor_h, mejor_delta, hay_apta,
            delta_min, delta_max, delta_final, paso_parada)


def mostrar_secuencia_alturas(h0, dh, pasos_ejecutados, cada_n):
    """Muestra la altura h cada 'cada_n' pasos."""
    print("\n--- Secuencia de alturas (cada " + str(cada_n) + " pasos) ---")
    if pasos_ejecutados == 0:
        print("No hay pasos ejecutados.")
        return
    for paso in range(1, pasos_ejecutados + 1):
        if paso % cada_n == 0 or paso == 1:
            h = h0 + (paso - 1) * dh
            print("Paso " + str(paso) + ": h = " + format(h, ".5f") + " m")


def comparar_dos_escenarios(escenarios):
    """Compara los dos ultimos escenarios guardados (menor deflexion gana)."""
    if len(escenarios) < 2:
        print("Se necesitan al menos 2 escenarios guardados (hay " +
              str(len(escenarios)) + ").")
        return
    a = escenarios[-2]
    b = escenarios[-1]
    print("\n--- Comparacion de los dos ultimos escenarios ---")
    for esc in (a, b):
        if esc["hay_apta"]:
            print(esc["nombre"] + ": mejor h = " + format(esc["mejor_h"], ".5f") +
                  " m, mejor delta = " + format(esc["mejor_delta"], ".4e") + " m")
        else:
            print(esc["nombre"] + ": sin opcion apta")

    if (not a["hay_apta"]) and (not b["hay_apta"]):
        print("Ningun escenario tuvo una opcion apta.")
    elif a["hay_apta"] and not b["hay_apta"]:
        print("Mejor escenario: " + a["nombre"] + " (el otro no tiene opcion apta).")
    elif b["hay_apta"] and not a["hay_apta"]:
        print("Mejor escenario: " + b["nombre"] + " (el otro no tiene opcion apta).")
    elif a["mejor_delta"] < b["mejor_delta"]:
        print("Menor deflexion: " + a["nombre"])
    elif b["mejor_delta"] < a["mejor_delta"]:
        print("Menor deflexion: " + b["nombre"])
    else:
        print("Ambos escenarios tienen la misma deflexion.")


# ---------------------------------------------------------------
# Lectura y validacion de entradas
# ---------------------------------------------------------------

def _es_numero_valido(texto):
    """Valida formato [signo]digitos[.digitos][e[signo]digitos] sin try/except."""
    i = 0
    n = len(texto)
    if n == 0:
        return False
    if texto[i] == "+" or texto[i] == "-":
        i = i + 1
    digitos = 0
    punto = False
    while i < n and (texto[i].isdigit() or (texto[i] == "." and not punto)):
        if texto[i] == ".":
            punto = True
        else:
            digitos = digitos + 1
        i = i + 1
    if digitos == 0:
        return False
    if i == n:
        return True
    if texto[i] != "e" and texto[i] != "E":
        return False
    i = i + 1
    if i < n and (texto[i] == "+" or texto[i] == "-"):
        i = i + 1
    exp_digitos = 0
    while i < n and texto[i].isdigit():
        exp_digitos = exp_digitos + 1
        i = i + 1
    return exp_digitos > 0 and i == n


def leer_numero_rango(mensaje, minimo):
    """Lee un decimal (acepta coma, signos y notacion cientifica) mayor que 'minimo'."""
    while True:
        texto = input(mensaje).strip().replace(",", ".")
        if not _es_numero_valido(texto):
            print("Entrada invalida. Ejemplos: 1500, 0.25, 0,25, 200e9.")
            continue
        valor = float(texto)
        if valor <= minimo:
            print("Fuera de rango: debe ser mayor que " + str(minimo) + ".")
            continue
        return valor


def leer_entero_rango(mensaje, minimo, maximo):
    """Lee un entero en [minimo, maximo]."""
    while True:
        texto = input(mensaje).strip()
        solo_digitos = texto
        if len(texto) > 0 and (texto[0] == "+" or texto[0] == "-"):
            solo_digitos = texto[1:]
        if not solo_digitos.isdigit():
            print("Entrada invalida: ingrese un numero entero.")
            continue
        valor = int(texto)
        if valor < minimo or valor > maximo:
            print("Fuera de rango: debe estar entre " + str(minimo) +
                  " y " + str(maximo) + ".")
            continue
        return valor


# ---------------------------------------------------------------
# Pruebas
# ---------------------------------------------------------------

def _casi_igual(a, b, tol=1e-6):
    return abs(a - b) <= tol * max(1.0, abs(b))


def probar():
    """Ejecuta 6 casos de prueba y muestra el conteo total."""
    total = 6
    ok = 0

    # 1. Inercia
    if _casi_igual(calcular_inercia(0.1, 0.2), 0.1 * 0.2 ** 3 / 12.0) and \
            calcular_inercia(0, 0.2) == 0.0 and calcular_inercia(0.1, -1) == 0.0:
        ok = ok + 1
    else:
        print("Fallo prueba 1: inercia")

    # 2. Deflexion (P=10 kN, L=4 m, E=200 GPa, I de 0.1x0.2) = 1e-3 m
    I = calcular_inercia(0.1, 0.2)
    if _casi_igual(calcular_deflexion(10000, 4, 200e9, I), 1e-3) and \
            calcular_deflexion(10000, 4, 200e9, 0.0) == 0.0:
        ok = ok + 1
    else:
        print("Fallo prueba 2: deflexion")

    # 3. Esfuerzo = M*c/I = 10000*0.1/I = 1.5e7 Pa
    if _casi_igual(calcular_esfuerzo(10000, 4, 0.2, I), 1.5e7) and \
            calcular_esfuerzo(10000, 4, 0.2, 0.0) == 0.0:
        ok = ok + 1
    else:
        print("Fallo prueba 3: esfuerzo")

    # 4. Masa = 7850*0.1*0.2*4 = 628 kg
    if _casi_igual(calcular_masa(0.1, 0.2, 4, 7850), 628.0) and \
            calcular_masa(0.1, 0.2, 0, 7850) == 0.0 and \
            calcular_masa(0.1, 0.2, 4, 0) == 0.0:
        ok = ok + 1
    else:
        print("Fallo prueba 4: masa")

    # 5. Evaluar estado
    if evaluar_estado(0.001, 0.011, 1e7, 250e6, 600, 800) == "SI" and \
            evaluar_estado(0.02, 0.011, 1e7, 250e6, 600, 800) == "NO" and \
            evaluar_estado(0.001, 0.011, 3e8, 250e6, 600, 800) == "NO" and \
            evaluar_estado(0.001, 0.011, 1e7, 250e6, 900, 800) == "NO":
        ok = ok + 1
    else:
        print("Fallo prueba 5: evaluar_estado")

    # 6. Simulacion completa y con parada por masa
    r1 = simular_viga(10000, 4, 200e9, 7850, 250e6, 0.1, 0.05, 0.01, 800, 20)
    r2 = simular_viga(10000, 4, 200e9, 7850, 250e6, 0.1, 0.05, 0.01, 300, 20)
    if r1[0] == 20 and r1[3] and _casi_igual(r1[1], 0.24) and r1[7] == 20 and \
            r2[0] == 5 and r2[7] == 6 and _casi_igual(r2[1], 0.09):
        ok = ok + 1
    else:
        print("Fallo prueba 6: simular_viga " + str(r1) + " " + str(r2))

    print("\nPruebas superadas: " + str(ok) + " de " + str(total))
    return ok == total


# ---------------------------------------------------------------
# Menu interactivo
# ---------------------------------------------------------------

def mostrar_resumen(datos, res):
    (pasos, mejor_h, mejor_delta, hay_apta,
     d_min, d_max, d_final, paso_parada) = res
    print("\n=== RESUMEN ===")
    print("Datos: P=" + str(datos["P"]) + " N, L=" + str(datos["L"]) +
          " m, E=" + str(datos["E"]) + " Pa, rho=" + str(datos["rho"]) +
          " kg/m3")
    print("       sigma_adm=" + str(datos["sigma_adm"]) + " Pa, b=" +
          str(datos["b"]) + " m, h0=" + str(datos["h0"]) + " m, dh=" +
          str(datos["dh"]) + " m, masa_max=" + str(datos["masa_max"]) + " kg")
    print("Pasos ejecutados: " + str(pasos))
    print("Paso de parada/fin: " + str(paso_parada))
    if hay_apta:
        print("Mejor altura apta: " + format(mejor_h, ".5f") + " m")
        print("Menor deflexion apta: " + format(mejor_delta, ".4e") + " m")
    else:
        print("Ninguna seccion cumplio todos los criterios.")
    print("Deflexion minima: " + format(d_min, ".4e") + " m")
    print("Deflexion maxima: " + format(d_max, ".4e") + " m")
    print("Deflexion final:  " + format(d_final, ".4e") + " m")


def ejecutar_programa():
    datos = None
    resultado = None
    escenarios = []

    while True:
        print("\n===== SIMULADOR DE VIGA RECTANGULAR (SI) =====")
        print("1. Ingresar datos")
        print("2. Ejecutar simulacion")
        print("3. Mostrar secuencia de alturas")
        print("4. Resumen completo y guardar escenario")
        print("5. Comparar los dos ultimos escenarios")
        print("6. Salir")
        opcion = leer_entero_rango("Opcion: ", 1, 6)

        if opcion == 1:
            print("\nReferencias rapidas:")
            print("  Acero:    E = 200e9 Pa, rho = 7850 kg/m3")
            print("  Aluminio: E = 69e9 Pa,  rho = 2700 kg/m3")
            datos = {}
            datos["P"] = leer_numero_rango("P, carga central [N]: ", 0.0)
            datos["L"] = leer_numero_rango("L, longitud [m]: ", 0.0)
            datos["E"] = leer_numero_rango("E, modulo de elasticidad [Pa]: ", 0.0)
            datos["rho"] = leer_numero_rango("rho, densidad [kg/m3]: ", 0.0)
            datos["sigma_adm"] = leer_numero_rango("sigma_adm [Pa]: ", 0.0)
            datos["b"] = leer_numero_rango("b, ancho [m]: ", 0.0)
            datos["h0"] = leer_numero_rango("h0, altura inicial [m]: ", 0.0)
            datos["dh"] = leer_numero_rango("dh, incremento de altura [m]: ", 0.0)
            datos["masa_max"] = leer_numero_rango("masa_max [kg]: ", 0.0)
            datos["max_pasos"] = leer_entero_rango("max_pasos: ", 1, 1000000)
            resultado = None
            print("Datos guardados.")

        elif opcion == 2:
            if datos is None:
                print("Primero ingrese los datos (opcion 1).")
            else:
                resultado = simular_viga(
                    datos["P"], datos["L"], datos["E"], datos["rho"],
                    datos["sigma_adm"], datos["b"], datos["h0"], datos["dh"],
                    datos["masa_max"], datos["max_pasos"])

        elif opcion == 3:
            if datos is None or resultado is None:
                print("Primero ejecute la simulacion (opcion 2).")
            else:
                cada_n = leer_entero_rango("Mostrar cada cuantos pasos: ", 1, 1000000)
                mostrar_secuencia_alturas(datos["h0"], datos["dh"], resultado[0], cada_n)

        elif opcion == 4:
            if datos is None or resultado is None:
                print("Primero ejecute la simulacion (opcion 2).")
            else:
                mostrar_resumen(datos, resultado)
                escenario = {
                    "nombre": "Escenario " + str(len(escenarios) + 1),
                    "mejor_h": resultado[1],
                    "mejor_delta": resultado[2],
                    "hay_apta": resultado[3],
                }
                escenarios.append(escenario)
                print("Guardado como " + escenario["nombre"] + ".")

        elif opcion == 5:
            comparar_dos_escenarios(escenarios)

        else:
            print("Hasta luego.")
            break


if __name__ == "__main__":
    ejecutar_programa()
        if valor < minimo or valor > maximo:
            print("Fuera de rango: debe estar entre " + str(minimo) +
                  " y " + str(maximo) + ".")
            continue
        return valor
