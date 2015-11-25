# Brief
List stores of a given application

# Path
```
v1/apps/:app_uuid/stores
```

# Path Params
1. app_uuid
    * Application UUID

# Params
1. token
    * Authorized access token.


# Request
```
GET /v1/apps/013583d2-f164-4eb3-9dfc-524076d4b204/stores?token=qfBI9dmfI4jkYARjsHC4hFLA7YpkLCfAG3LO70ppg7U= HTTP/1.1
Host: localhost:3000
Cache-Control: no-cache
```

# Response
```json
{
    "count": "4",
    "data": [
        {
            "store_uuid": "aaaaaaaa-aaaa-aaaa-aaaa-aaaaaaaaaaaa",
            "store_name": "揚曦藝文空間",
            "store_intro": "墨綠草綠交織的青苔 像潑墨山水般的渲染在女兒牆上\n紅瓦斜頂下的半樓空間 道盡了璋泉物語\n現代主義的簡潔俐落 隨著迪化街延伸西方線條\n漫步俯仰間嗅到的是富足有餘的台灣味\n鐫刻家徽無聲地代言大戶精神\n巴洛克式浮雕弧線 見證了無人不曉的日治永樂町\n一進又一進的東西向景深 穿越整世紀的風華\n揚曦 就座落在這無可取代的輝煌大稻埕\n謙謙內斂---向藝術致敬",
            "store_address": "103 台北市大同區迪化街一段294號",
            "store_tel": "02-2550-2808",
            "store_website": "https://www.facebook.com/yangxiart/timeline",
            "store_booking": null,
            "store_note": null,
            "store_longitude": "121.50923",
            "store_latitude": "25.061234",
            "store_logo": "logo.jpg",
            "store_wifi": "1",
            "store_icg": "0",
            "store_chat": "1",
            "store_flyer": "1",
            "store_listimg": "list.jpg",
            "store_headerimg": "header.jpg"
        },
        {
            "store_uuid": "58185e04-10a6-4947-b469-094a7a5a2f11",
            "store_name": "上海徐家匯店",
            "store_intro": "G+想创造一个特别的产品体验空间，在这裡享受着咖啡美食与创想科技触碰。\n随着意大利顶级咖啡的香味，享受特色的科技支援服务，手指与科技的互动，味觉与嗅觉的触碰，激起绚丽的火花，你也许感觉到科技生活就是如此。",
            "store_address": "上海市徐匯區漕溪北路561號",
            "store_tel": "86-021-64861004",
            "store_website": "http://g-plus.cn/",
            "store_booking": null,
            "store_note": null,
            "store_longitude": "121.43745",
            "store_latitude": "31.18815",
            "store_logo": "logo.png",
            "store_wifi": "1",
            "store_icg": "0",
            "store_chat": "0",
            "store_flyer": "1",
            "store_listimg": "list.jpg",
            "store_headerimg": "header.jpg"
        },
        {
            "store_uuid": "94602b80-d1d4-11e4-8966-875d606e920a",
            "store_name": "馬卡波羅股份有限公司",
            "store_intro": "成立於102年十月，馬卡波羅是一家致力於提供優質互聯網，雲端科技以及行動應用服務的新創公司。我們的使命是成為亞太地區移動互聯網平台的領導地位公司，來協助更多的中小企業成長發展。",
            "store_address": "3F., No.183, Sec 1, Xinguang Rd., Wenshan Dist.,\nTaipei City 116, Taiwan (R.O.C.)",
            "store_tel": "+886-2-2937-0935",
            "store_website": "http://www.marcapollo.com.tw/",
            "store_booking": null,
            "store_note": null,
            "store_longitude": "121.574016",
            "store_latitude": "24.993218",
            "store_logo": "logo.png",
            "store_wifi": "1",
            "store_icg": "0",
            "store_chat": "1",
            "store_flyer": "1",
            "store_listimg": "marca_list.jpg",
            "store_headerimg": "marca_header.jpg"
        },
        {
            "store_uuid": "ssssssss-ssss-ssss-ssss-ssssssssssss",
            "store_name": "精元台中店",
            "store_intro": "精元成立於 1975 年，是全球電腦輸入裝置的主要供應商。\n提供高品質、具有價格競爭力的產品。",
            "store_address": "台中市大雅區昌平路4段475號",
            "store_tel": "+886-4-25686983",
            "store_website": "http://www.sunrex.com.tw/",
            "store_booking": null,
            "store_note": null,
            "store_longitude": "121.574016",
            "store_latitude": "24.993218",
            "store_logo": "logo.png",
            "store_wifi": "1",
            "store_icg": "0",
            "store_chat": "1",
            "store_flyer": "1",
            "store_listimg": "list.png",
            "store_headerimg": "sunrex_header.jpg"
        }
    ]
}
```