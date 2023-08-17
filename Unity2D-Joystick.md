```C#
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using UnityEngine.EventSystems;

public class JoyStick : MonoBehaviour, IPointerDownHandler, IPointerUpHandler, IDragHandler
{
    public RectTransform rect_Back;
    public RectTransform rect_Joy;
    PlayerBoss playerBoss;

    float radius;
    
    public GameObject player;
    float moveSpeed = 0.5f;
    
    bool isTouch = false;
    Vector3 movePosition;

    void Start()
    {
        radius = rect_Back.rect.width * 0.25f;
        playerBoss = GameObject.Find("Player").GetComponent<PlayerBoss>();
    }

    void Update()
    {
        if (isTouch)
            player.transform.position += movePosition;
    }

    public void OnDrag(PointerEventData eventData)
    {
        Vector2 value = eventData.position - (Vector2)rect_Back.position;

        value = Vector2.ClampMagnitude(value, radius);

        rect_Joy.localPosition = value;

        float distance = Vector2.Distance(rect_Back.position, rect_Joy.position) / radius;
        value = value.normalized;

        movePosition = new Vector3(value.x * moveSpeed * distance * Time.fixedDeltaTime,
                                    value.y * moveSpeed * distance * Time.fixedDeltaTime, 0f);

        
    }

    public void OnPointerDown(PointerEventData eventData)
    {
        isTouch = true;
    }

    public void OnPointerUp(PointerEventData eventData)
    {
        isTouch = false;
        rect_Joy.localPosition = Vector3.zero;
        movePosition = Vector3.zero;
    }
}
```