# Fejlesztési napló

## 2026. október 15. – Első tesztprojekt

Unity rendszerrel való ismerkedés.

Player Sprite(Square) létrehozása, átnevezése, Rigidbody 2D Capsule Collider 2D hozzárendelés.

Ground Sprite(Square) létrehozása és Box Collider 2D hozzárendelés

Kezdteleges PlayerMovement MonoBehaviour script létrehozás és a Playerhez rendelés

Beállításokban Edit->Project Settings->Player->Active Input Handling->Both átállítás hogy a régi és új input kezelést is fogadja.

## 2026. november 12. – Fő projekt 

Kezdetleges Assetek (Audio,Music,Player,Prefab,Enemy,Background,Items,Tiles)

Background és Player Spirteok létrehozása azokhoz asset rendelve.

Backgroundhoz Layer orderek és size(width) módosítások, Draw Mode Tiled, Sorting layer létrehozása és background elemek hozzáadása

Playerhez Player Controller Script és Player Input 

RigidBody gravity scale és freeze rotation 

Player Input behavior invoke unity events

Player Controller Mono Sciprt 

public void OnMove(InputAction.CallbackContext context)
    {
        moveInput = context.ReadValue<Vector2>();
        IsMoving = moveInput != Vector2.zero;
    }
    
    Unity új Input Systemjével olvassa be a játékos mozgási irányát, például a WASD vagy a nyílbillentyűk segítségével.
    
    private void Awake()
    {
        rb = GetComponent<Rigidbody2D>();
    }
    
Eltárolja a Player GameObjecten található Rigidbody2D komponenst.

     private void FixedUpdate()
    {
        rb.linearVelocity = new Vector2(moveInput.x * walkSpeed,rb.linearVelocity.y);
    }
A Player vízszintes mozgását vezérli

Cinemachine követő kamera beállítása deadzone és lookahead értékek tesztelése

## 2026. november 26. – Mozgás és Animációk

Parallax háttér működésének megértése Position = Origin + (Travel * Parallax) működésen alapuló megvalósítás, parallax word fájl részletezi ennek működését

Háttér spriteok szeparálása mélység szerint és azok mélységtől függő mozgása 

3D nézet és X koordináták beállítása a Main Camera és Player hozzárendelése

Cinematic camera lens Far Clip Plane és Near Clip Plane állítása 

Orthograpic Size állítása hogy a kamera mennyire legyen beközelítve

Idle animációk kiválasztása és Animaton windowba behúzása, Sample size 60 helyett -> 10

Clip létrehozása az Idle a Walk és Run animációkhoz majd ezek hozzárendelése

Animator windowban Sub state machine létrehozása a Ground mozgásokhoz és az Entryhez kötés majd a korábbi animációk beszúrása, törlése. Default state  (statemachine)

Transitionok létrehozása (isMoving, isRunning) idle walk és run között isMoving Bool paraméteren keresztül majd conditions beállítása ezekhez

isMoving és isRunning SerialiseField-elése hogy inspectorban is látható legyen az állapotuk 

Animator komponens létrehozása és a jelenlegi mozgáshoz való rendelés input alapján 

Transition duration és Exit time nullára állítása az azonnali állapotváltozásért

Functionok hozzáadása a Run és Move eventekhez, prefabhoz adás

Run speed és currentmovespeed beállítása a IsMoving és IsRunning változók ellenőrzésével

Karakter irányba állítása x koordináta változás esetén és isfacingright bool változó mentén

PlayerController action map beállítása a futáshoz, LSHIFT keyboard bind

Statikus segédosztály létrehozása amely egy helyen tárolja az animációs paramétereket így egy helyen kell csak a stringet ellenőrizni, elírás elkerülése és átláthatóbb

