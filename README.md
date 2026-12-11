# Demostración MAB - Comandos probados

## 1. H1 - Consultar autenticación

```bash
curl -fsS http://127.0.0.1:8080/api/estado |
python3 -c 'import json,sys; e=json.load(sys.stdin); print("Estado:",e.get("estado"),"Usuario:",e.get("usuario"))'
```

## 2. CTRL-2 - Consultar sesión del padre

```bash
curl -fsS http://127.0.0.1:5000/sessions |
python3 -c 'import json,sys; s=json.load(sys.stdin)["sessions"]; print(json.dumps(s.get("fa:16:3e:b6:96:08"),indent=2))'
```

## 3. CTRL-2 - Iniciar monitor y dejarlo corriendo

```bash
sudo docker exec -i policy_mapper python -u - <<'PY'
import json, time, urllib.request, base64

mac = "02:7a:14:00:00:75"
dpid = "of:0000e6925d87354b"
auth = base64.b64encode(b"onos:rocks").decode()

def get(url, onos=False):
    req = urllib.request.Request(url)
    if onos:
        req.add_header("Authorization", "Basic " + auth)
    with urllib.request.urlopen(req, timeout=5) as r:
        return json.load(r)

previous = None
print("MONITOR LISTO", flush=True)

while True:
    try:
        padre = get("http://127.0.0.1:5000/sessions")["sessions"].get(
            "fa:16:3e:b6:96:08"
        )
        hijas = get("http://r2-mab-vm:5001/sessions")["sessions"]
        flows = get(
            f"http://onos:8181/onos/v1/flows/{dpid}", True
        )["flows"]

        estado = {
            "padre": bool(padre),
            "rol": padre.get("rol") if padre else None,
            "vlan_padre": padre.get("vlan") if padre else None,
            "parent_id": padre.get("session_id") if padre else None,
            "hijas": [c for c in hijas if c["mac"].lower() == mac],
            "flujos": [
                (f["id"], f["state"], f["priority"])
                for f in flows
                if any(
                    c.get("type") == "ETH_SRC"
                    and c.get("mac", "").lower() == mac
                    for c in f.get("selector", {}).get("criteria", [])
                )
            ],
        }

        if estado != previous:
            print(time.strftime("%H:%M:%S"), json.dumps(estado), flush=True)
            previous = estado

    except Exception as e:
        print("ERROR:", str(e), flush=True)

    time.sleep(1)
PY
```

## 4. H1 - Crear hija y esperar a que termine el bloque

```bash
sudo bash <<'SH'
set -eu
trap 'ip link del mabexpo 2>/dev/null || true' EXIT

ip link add mabexpo link ens4 \
  address 02:7a:14:00:00:75 type macvlan mode bridge
ip link set mabexpo up

for i in $(seq 1 6); do
  arping -c 1 -w 2 -I mabexpo -s 0.0.0.0 10.0.1.254 || true
  sleep 5
done
SH
```

## 5. H1 - Desconectar; esperar en CTRL-2 padre false, hijas y flujos vacíos

```bash
curl -fsS --max-time 10 -H 'Content-Type: application/json' \
  -d '{}' http://127.0.0.1:8080/api/desconectar
```

## 6. H1 - Reconectar; esperar en CTRL-2 al padre con nuevo parent_id

```bash
curl -fsS --max-time 15 -H 'Content-Type: application/json' \
  -d '{"usuario":"alumno01"}' http://127.0.0.1:8080/api/conectar
```

## 7. H1 - Crear nuevamente la misma hija

```bash
sudo bash <<'SH'
set -eu
trap 'ip link del mabexpo 2>/dev/null || true' EXIT

ip link add mabexpo link ens4 \
  address 02:7a:14:00:00:75 type macvlan mode bridge
ip link set mabexpo up

for i in $(seq 1 6); do
  arping -c 1 -w 2 -I mabexpo -s 0.0.0.0 10.0.1.254 || true
  sleep 5
done
SH
```

## 8. CTRL-2 - Detener monitor después de ver la hija ACTIVE y el flujo ADDED

Presionar **Ctrl+C**.

