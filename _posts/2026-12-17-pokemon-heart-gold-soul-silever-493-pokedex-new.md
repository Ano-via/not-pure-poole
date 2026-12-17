---
layout: post
title: 口袋妖怪心金·魂银493全精灵图鉴捕获列表 NEW 
tags: [宠物小精灵, 口袋妖怪, 神奇宝贝, 宝可梦, 心金魂银]
date: 2025-08-25 11:15 +0800
---
<style>
  td:nth-child(2) {
    min-width: 64px;
  }
  td img {
    max-height: 100px;
    height: auto;
    width: auto;
    display: block;
  }
  .floating-buttons {
      position: fixed;
      bottom: 20px;
      right: 20px;
      display: flex;
      flex-direction: column;
      gap: 10px;
      z-index: 1000;
    }

    .floating-buttons button {
      padding: 10px 15px;
      border: none;
      border-radius: 8px;
      background-color: #4CAF50;
      color: white;
      font-size: 14px;
      cursor: pointer;
      box-shadow: 0 2px 6px rgba(0, 0, 0, 0.3);
      transition: background-color 0.3s ease;
    }

    .floating-buttons button:hover {
      background-color: #45a049;
    }
</style>

<div class="floating-buttons">
  <button onclick="location.hash='#001'">Gen 1</button>
  <button onclick="location.hash='#152'">Gen 2</button>
  <button onclick="location.hash='#252'">Gen 3</button>
  <button onclick="location.hash='#387'">Gen 4</button>
</div>
<div>
<input id="numfilter" placeholder="123,456,789" />
<button onclick="real_numfilter()">筛选特定编号</button>
</div>
<div id="filters">
  <button onclick="filter('')">全部</button>

  <button onclick="filter('级进化|LV.')">等级进化</button>
    <button onclick="filter('之石')">进化石</button>
    <button onclick="filter('生蛋')">生蛋</button>
  	<button onclick="filter('复活')">复活</button>    
    <button onclick="filter('亲密度')">亲密度进化</button>
    <button onclick="filter('携带')">携带道具进化</button>
    <button onclick="filter('周二')">周二</button>
    <button onclick="filter('周三')">周三</button>
    <button onclick="filter('周四')">周四</button>
    <button onclick="filter('周五')">周五</button>
    <button onclick="filter('周六')">周六</button>
    <button onclick="filter('大木博士')">大木博士讲座</button>
    <button onclick="filter('芳缘')">芳缘广播</button>
    <button onclick="filter('神奥')">神奥广播</button>
    <!-- 道路筛选按钮 -->
    <button onclick="filter('1号道路')">1号道路</button>
    <button onclick="filter('2号道路')">2号道路</button>
    <button onclick="filter('3号道路')">3号道路</button>
    <button onclick="filter('4号道路')">4号道路</button>
    <button onclick="filter('5号道路')">5号道路</button>
    <button onclick="filter('6号道路')">6号道路</button>
    <button onclick="filter('7号道路')">7号道路</button>
    <button onclick="filter('8号道路')">8号道路</button>
    <button onclick="filter('9号道路')">9号道路</button>
    <button onclick="filter('10号道路')">10号道路</button>
    <button onclick="filter('11号道路')">11号道路</button>
    <button onclick="filter('12号道路')">12号道路</button>
    <button onclick="filter('13号道路')">13号道路</button>
    <button onclick="filter('14号道路')">14号道路</button>
    <button onclick="filter('15号道路')">15号道路</button>
    <button onclick="filter('16号道路')">16号道路</button>
    <button onclick="filter('17号道路')">17号道路</button>
    <button onclick="filter('18号道路')">18号道路</button>
    <button onclick="filter('19号道路')">19号道路</button>
    <button onclick="filter('19号水路')">19号水路</button>
    <button onclick="filter('22号道路')">22号道路</button>
    <button onclick="filter('24号道路')">24号道路</button>
    <button onclick="filter('25号道路')">25号道路</button>
    <button onclick="filter('26号道路')">26号道路</button>
    <button onclick="filter('27号道路')">27号道路</button>
    <button onclick="filter('27号道路瀑布洞穴')">27号道路瀑布洞穴</button>
    <button onclick="filter('28号道路')">28号道路</button>
    <button onclick="filter('29号道路')">29号道路</button>
    <button onclick="filter('30号道路')">30号道路</button>
    <button onclick="filter('31号道路')">31号道路</button>
    <button onclick="filter('32号道路')">32号道路</button>
    <button onclick="filter('33号道路')">33号道路</button>
    <button onclick="filter('34号道路')">34号道路</button>
    <button onclick="filter('35号道路')">35号道路</button>
    <button onclick="filter('36号道路')">36号道路</button>
    <button onclick="filter('37号道路')">37号道路</button>
    <button onclick="filter('38号道路')">38号道路</button>
    <button onclick="filter('39号道路')">39号道路</button>
    <button onclick="filter('40号水路')">40号水路</button>
    <button onclick="filter('41号水路')">41号水路</button>
    <button onclick="filter('42号道路')">42号道路</button>
    <button onclick="filter('43号道路')">43号道路</button>
    <button onclick="filter('44号道路')">44号道路</button>
    <button onclick="filter('45号道路')">45号道路</button>
    <button onclick="filter('46号道路')">46号道路</button>
    <button onclick="filter('47号道路')">47号道路</button>
    <button onclick="filter('47号道路左边的洞穴')">47号道路左边的洞穴</button>
    <button onclick="filter('48号道路')">48号道路</button>
    <button onclick="filter('阿露夫遗迹')">阿露夫遗迹</button>
    <button onclick="filter('白银山')">白银山</button>
    <button onclick="filter('白银山小洞穴')">白银山小洞穴</button>
    <button onclick="filter('冰天地洞穴')">冰天地洞穴</button>
    <button onclick="filter('彩虹市')">彩虹市</button>
    <button onclick="filter('彩虹市游戏中心')">彩虹市游戏中心</button>
    <button onclick="filter('常磐森林')">常磐森林</button>
    <button onclick="filter('常磐市')">常磐市</button>
    <button onclick="filter('呆呆兽之井')">呆呆兽之井</button>
    <button onclick="filter('地鼠洞穴')">地鼠洞穴</button>
    <button onclick="filter('断崖洞穴')">断崖洞穴</button>
    <button onclick="filter('愤怒湖')">愤怒湖</button>
    <button onclick="filter('冠军之路')">冠军之路</button>
    <button onclick="filter('黄金市游戏中心')">黄金市游戏中心</button>
    <button onclick="filter('吉野市')">吉野市</button>
    <button onclick="filter('焦塔')">焦塔</button>
    <button onclick="filter('桔梗市')">桔梗市</button>
    <button onclick="filter('卡吉镇火箭队基地')">卡吉镇火箭队基地</button>
    <button onclick="filter('连接洞穴')">连接洞穴</button>
    <button onclick="filter('龙之谷')">龙之谷</button>
    <button onclick="filter('喇叭芽之塔')">喇叭芽之塔</button>
    <button onclick="filter('铃铃塔')">铃铃塔</button>
    <button onclick="filter('满金市')">满金市</button>
    <button onclick="filter('月见山')">月见山</button>
    <button onclick="filter('尼比市')">尼比市</button>
    <button onclick="filter('尼比市博物馆')">尼比市博物馆</button>
    <button onclick="filter('桧皮市')">桧皮市</button>
    <button onclick="filter('浅红市')">浅红市</button>
    <button onclick="filter('浅葱市')">浅葱市</button>
    <button onclick="filter('三周目真新镇研究所')">三周目真新镇研究所</button>
    <button onclick="filter('烧焦塔')">烧焦塔</button>
    <button onclick="filter('狩猎区域')">狩猎区域</button>
    <button onclick="filter('双子岛')">双子岛</button>
    <button onclick="filter('桐森林')">桐森林</button>
    <button onclick="filter('漩涡岛')">漩涡岛</button>
    <button onclick="filter('岩山洞穴')">岩山洞穴</button>
    <button onclick="filter('研钵山')">研钵山</button>
    <button onclick="filter('英凯湖')">英凯湖</button>
    <button onclick="filter('湛蓝市')">湛蓝市</button>
    <button onclick="filter('真新镇')">真新镇</button>
    <button onclick="filter('自然公园')">自然公园</button>
    <button onclick="filter('枯叶市')">枯叶市</button>
    <button onclick="filter('枯叶市俱乐部')">枯叶市俱乐部</button>
    <button onclick="filter('希鲁夫公司')">希鲁夫公司</button>
    <button onclick="filter('红莲岛')">红莲岛</button>
    <button onclick="filter('华蓝洞穴')">华蓝洞穴</button>
    <button onclick="filter('华蓝市')">华蓝市</button>
    <button onclick="filter('黄金市')">黄金市</button>
    <button onclick="filter('若叶镇')">若叶镇</button>
</div>

<table>
    <thead>
        <tr>
            <th>全国编号</th>
            <th>图片</th>
            <th>名称</th>
            <th>获取方式</th>
        </tr>
    </thead>
    <tbody id="pokeTable">
        <tr>
            <td>1</td>
            <td><img src="https://www.serebii.net/pokemon/art/001.png"></td>
            <td>妙蛙种子</td>
            <td>29号道路｜草地（早晨/白天）｜Lv.3｜10%<br>常磐森林｜草地（全天）｜Lv.55｜10%</td>
        </tr>
        <tr>
            <td>2</td>
            <td><img src="https://www.serebii.net/pokemon/art/002.png"></td>
            <td>妙蛙草</td>
            <td>35号道路｜草地（夜晚）｜Lv.15｜10%<br>进化｜由妙蛙种子升级（等级 16）</td>
        </tr>
        <tr>
            <td>3</td>
            <td><img src="https://www.serebii.net/pokemon/art/003.png"></td>
            <td>妙蛙花</td>
            <td>27号道路｜草地（白天）｜Lv.42｜10%<br>进化｜由妙蛙草升级（等级 32）</td>
        </tr>
        <tr>
            <td>4</td>
            <td><img src="https://www.serebii.net/pokemon/art/004.png"></td>
            <td>小火龙</td>
            <td>1号道路｜草地（全天）｜Lv.55｜10%<br>29号道路｜草地（早晨）｜Lv.3｜10%<br>6号道路｜草地（夜晚）｜Lv.43｜20%</td>
        </tr>
        <tr>
            <td>5</td>
            <td><img src="https://www.serebii.net/pokemon/art/005.png"></td>
            <td>火恐龙</td>
            <td>16号道路｜草地（夜晚）｜Lv.48｜10%<br>进化｜由小火龙升级（等级 16）</td>
        </tr>
        <tr>
            <td>6</td>
            <td><img src="https://www.serebii.net/pokemon/art/006.png"></td>
            <td>喷火龙</td>
            <td>冠军之路 1楼｜草地（白天）｜Lv.47｜5%<br>进化｜由火恐龙升级（等级 36）</td>
        </tr>
        <tr>
            <td>7</td>
            <td><img src="https://www.serebii.net/pokemon/art/007.png"></td>
            <td>杰尼龟</td>
            <td>29号道路｜草地（早晨）｜Lv.3｜10%<br>4号道路｜草地（全天）｜Lv.50｜10%<br>双子岛 地下4楼｜冲浪｜Lv.35–45｜5%</td>
        </tr>
        <tr>
            <td>8</td>
            <td><img src="https://www.serebii.net/pokemon/art/008.png"></td>
            <td>卡咪龟</td>
            <td>27号道路｜冲浪｜Lv.20–50｜5%<br>进化｜由杰尼龟升级（等级 16）</td>
        </tr>
        <tr>
            <td>9</td>
            <td><img src="https://www.serebii.net/pokemon/art/009.png"></td>
            <td>水箭龟</td>
            <td>28号道路｜冲浪｜Lv.40–50｜5%<br>进化｜由卡咪龟升级（等级 36）</td>
        </tr>
        <tr>
            <td>10</td>
            <td><img src="https://www.serebii.net/pokemon/art/010.png"></td>
            <td>绿毛虫</td>
            <td>29号道路｜草地（白天）｜Lv.3｜10%<br>2号道路（北·常磐森林上方）｜草地大量出现｜Lv.50<br>2号道路（北·常磐森林上方）｜草地（早晨/白天）｜Lv.60｜1%<br>2号道路（北·常磐森林上方）｜草地（早晨）｜Lv.50｜30%<br>2号道路（北·常磐森林上方）｜草地（白天）｜Lv.50｜20%<br>2号道路（南·常磐森林下方）｜草地大量出现｜Lv.51<br>2号道路（南·常磐森林下方）｜草地（早晨/白天）｜Lv.51｜30%<br>2号道路（南·常磐森林下方）｜草地（早晨/白天）｜Lv.56｜1%<br>30号道路｜草地（早晨）｜Lv.3｜20%<br>30号道路｜草地（白天）｜Lv.3｜10%<br>30号道路｜草地（白天）｜Lv.4｜5%<br>31号道路｜草地（早晨/白天）｜Lv.4｜20%<br>31号道路｜草地（早晨/白天）｜Lv.5｜5%<br>常磐森林｜草地（早晨/白天）｜Lv.50｜40%<br>栎树林｜草地大量出现｜Lv.8<br>栎树林｜草地（早晨）｜Lv.8｜40%<br>栎树林｜草地（白天）｜Lv.8｜30%<br>自然公园（捕虫大赛）｜广播(丰缘之声)｜Lv.10<br>自然公园（捕虫大赛）｜广播(神奥之声)｜Lv.10<br>自然公园（捕虫大赛）｜草地大量出现｜Lv.10<br>自然公园（捕虫大赛）｜草地（全天）｜Lv.10｜65%<br>自然公园（捕虫大赛）｜草地（全天）｜Lv.12｜30%<br>自然公园（捕虫大赛）｜草地（全天）｜Lv.14｜5%<br>自然公园｜草地大量出现｜Lv.15<br>自然公园｜草地（早晨）｜Lv.15｜40%<br>自然公园｜草地（白天）｜Lv.15｜30%</td>
        </tr>
        <tr>
            <td>11</td>
            <td><img src="https://www.serebii.net/pokemon/art/011.png"></td>
            <td>铁甲蛹</td>
            <td>29号道路｜草地（夜晚）｜Lv.3｜10%<br>2号道路（北·常磐森林上方）｜草地（早晨）｜Lv.55｜20%<br>2号道路（南·常磐森林下方）｜草地（早晨/白天）｜Lv.55｜20%<br>30号道路｜草地（早晨/白天）｜Lv.4｜10%<br>31号道路｜草地（早晨/白天）｜Lv.5｜10%<br>常磐森林｜草地（早晨/白天）｜Lv.50｜10%<br>常磐森林｜草地（早晨）｜Lv.55｜10%<br>栎树林｜草地（早晨）｜Lv.8｜30%<br>栎树林｜草地（白天）｜Lv.8｜10%<br>栎树林｜草地（白天）｜Lv.9｜5%<br>自然公园｜草地（早晨/白天）｜Lv.15｜30%<br>进化｜由绿毛虫升级（等级 7）</td>
        </tr>
        <tr>
            <td>12</td>
            <td><img src="https://www.serebii.net/pokemon/art/012.png"></td>
            <td>巴大蝶</td>
            <td>2号道路（北·常磐森林上方）｜草地（早晨/白天）｜Lv.60｜10%<br>2号道路（南·常磐森林下方）｜草地（早晨）｜Lv.56｜10%<br>47号道路｜草地（夜晚）｜Lv.42｜10%<br>常磐森林｜草地（早晨）｜Lv.60｜10%<br>进化｜由铁甲蛹升级（等级 10）</td>
        </tr>
        <tr>
            <td>13</td>
            <td><img src="https://www.serebii.net/pokemon/art/013.png"></td>
            <td>独角虫</td>
            <td>30号道路｜草地（白天）｜Lv.4｜10%</td>
        </tr>
        <tr>
            <td>14</td>
            <td><img src="https://www.serebii.net/pokemon/art/014.png"></td>
            <td>铁壳蛹</td>
            <td>30号道路｜草地（夜晚）｜Lv.4｜10%<br>进化｜由独角虫升级（等级 7）</td>
        </tr>
        <tr>
            <td>15</td>
            <td><img src="https://www.serebii.net/pokemon/art/015.png"></td>
            <td>大针蜂</td>
            <td>44号道路｜草地（白天）｜Lv.35｜10%<br>进化｜由铁壳蛹升级（等级 10）</td>
        </tr>
        <tr>
            <td>16</td>
            <td><img src="https://www.serebii.net/pokemon/art/016.png"></td>
            <td>波波</td>
            <td>1号道路｜草地（早晨/白天）｜Lv.52｜30%<br>1号道路｜草地（早晨/白天）｜Lv.54｜5%<br>1号道路｜草地（早晨）｜Lv.53｜10%<br>1号道路｜草地（白天）｜Lv.53｜5%<br>25号道路｜草地（早晨/白天）｜Lv.50｜30%<br>29号道路｜草地大量出现｜Lv.2<br>29号道路｜草地（早晨/白天）｜Lv.4｜5%<br>29号道路｜草地（早晨）｜Lv.2｜10%<br>29号道路｜草地（白天）｜Lv.2｜20%<br>2号道路（北·常磐森林上方）｜草地（早晨/白天）｜Lv.50｜20%<br>2号道路（北·常磐森林上方）｜草地（早晨/白天）｜Lv.55｜10%<br>2号道路（南·常磐森林下方）｜草地（早晨/白天）｜Lv.51｜20%<br>2号道路（南·常磐森林下方）｜草地（早晨/白天）｜Lv.55｜10%<br>2号道路（南·常磐森林下方）｜草地（白天）｜Lv.56｜5%<br>30号道路｜草地大量出现｜Lv.2<br>30号道路｜草地（早晨/白天）｜Lv.2｜20%<br>30号道路｜草地（早晨/白天）｜Lv.4｜10%<br>31号道路｜草地大量出现｜Lv.3<br>31号道路｜草地（早晨/白天）｜Lv.3｜20%<br>35号道路｜草地（早晨）｜Lv.16｜5%<br>35号道路｜草地（白天）｜Lv.16｜4%<br>36号道路｜草地（早晨/白天）｜Lv.15｜10%<br>36号道路｜草地（早晨）｜Lv.18｜4%<br>37号道路｜草地大量出现｜Lv.14<br>37号道路｜草地（早晨）｜Lv.14｜30%<br>37号道路｜草地（早晨）｜Lv.20｜10%<br>37号道路｜草地（白天）｜Lv.14｜20%<br>5号道路｜草地大量出现｜Lv.48<br>5号道路｜草地（早晨/白天）｜Lv.55｜10%<br>5号道路｜草地（早晨）｜Lv.48｜30%<br>5号道路｜草地（早晨）｜Lv.50｜20%<br>5号道路｜草地（白天）｜Lv.48｜20%<br>5号道路｜草地（白天）｜Lv.50｜10%<br>6号道路｜草地大量出现｜Lv.43<br>6号道路｜草地（早晨/白天）｜Lv.44｜20%<br>6号道路｜草地（早晨）｜Lv.43｜30%<br>6号道路｜草地（白天）｜Lv.43｜20%<br>常磐森林｜草地（早晨/白天）｜Lv.55｜10%<br>常磐森林｜草地（白天）｜Lv.60｜5%<br>自然公园｜草地（早晨）｜Lv.17｜19%<br>自然公园｜草地（白天）｜Lv.17｜14%</td>
        </tr>
        <tr>
            <td>17</td>
            <td><img src="https://www.serebii.net/pokemon/art/017.png"></td>
            <td>比比鸟</td>
            <td>13号道路｜草地（早晨/白天）｜Lv.50｜10%<br>13号道路｜草地（早晨/白天）｜Lv.52｜5%<br>14号道路｜草地（早晨/白天）｜Lv.54｜5%<br>14号道路｜草地（早晨/白天）｜Lv.55｜10%<br>15号道路｜草地（早晨/白天）｜Lv.55｜10%<br>25号道路｜草地（早晨/白天）｜Lv.55｜5%<br>2号道路（北·常磐森林上方）｜草地（早晨）｜Lv.60｜5%<br>2号道路（北·常磐森林上方）｜草地（白天）｜Lv.60｜9%<br>2号道路（南·常磐森林下方）｜草地（早晨）｜Lv.56｜5%<br>2号道路（南·常磐森林下方）｜草地（白天）｜Lv.56｜9%<br>34号道路｜草地（白天）｜Lv.12｜10%<br>37号道路｜草地（白天）｜Lv.20｜5%<br>43号道路｜草地（早晨/白天）｜Lv.22｜10%<br>43号道路｜草地（早晨）｜Lv.24｜5%<br>8号道路｜草地大量出现｜Lv.47<br>8号道路｜草地（早晨）｜Lv.47｜30%<br>8号道路｜草地（早晨）｜Lv.49｜30%<br>8号道路｜草地（早晨）｜Lv.51｜1%<br>8号道路｜草地（白天）｜Lv.49｜10%<br>常磐森林｜草地（早晨）｜Lv.60｜4%<br>进化｜由波波升级（等级 18）</td>
        </tr>
        <tr>
            <td>18</td>
            <td><img src="https://www.serebii.net/pokemon/art/018.png"></td>
            <td>大比鸟</td>
            <td>擂钵山（瀑布上方房间）｜草地（白天）｜Lv.39｜10%<br>进化｜由比比鸟升级（等级 36）</td>
        </tr>
        <tr>
            <td>19</td>
            <td><img src="https://www.serebii.net/pokemon/art/019.png"></td>
            <td>小拉达</td>
            <td>11号道路｜草地（全天）｜Lv.46｜30%<br>1号道路｜草地（全天）｜Lv.52｜30%<br>1号道路｜草地（夜晚）｜Lv.53｜10%<br>1号道路｜草地（夜晚）｜Lv.56｜5%<br>22号道路｜草地大量出现｜Lv.53<br>22号道路｜草地（夜晚）｜Lv.54｜5%<br>22号道路｜草地（早晨）｜Lv.53｜30%<br>22号道路｜草地（白天/夜晚）｜Lv.53｜20%<br>29号道路｜草地（夜晚）｜Lv.2｜5%<br>29号道路｜草地（早晨/白天）｜Lv.4｜5%<br>30号道路｜草地（夜晚）｜Lv.3｜20%<br>30号道路｜草地（夜晚）｜Lv.4｜10%<br>31号道路｜草地（夜晚）｜Lv.4｜20%<br>32号道路｜草地（夜晚）｜Lv.4｜30%<br>32号道路｜草地（早晨/白天）｜Lv.4｜20%<br>32号道路｜草地（早晨）｜Lv.10｜1%<br>32号道路｜草地（白天）｜Lv.10｜6%<br>33号道路｜草地（全天）｜Lv.9｜30%<br>33号道路｜草地（白天）｜Lv.11｜5%<br>34号道路｜草地（夜晚）｜Lv.11｜20%<br>34号道路｜草地（夜晚）｜Lv.14｜4%<br>34号道路｜草地（早晨/白天）｜Lv.14｜5%<br>34号道路｜草地（早晨）｜Lv.11｜30%<br>38号道路｜草地（早晨）｜Lv.18｜20%<br>39号道路｜草地大量出现｜Lv.19<br>39号道路｜草地（早晨）｜Lv.19｜20%<br>3号道路｜草地（夜晚）｜Lv.51｜30%<br>3号道路｜草地（夜晚）｜Lv.56｜10%<br>3号道路｜草地（早晨/白天）｜Lv.51｜20%<br>3号道路｜草地（早晨/白天）｜Lv.56｜5%<br>46号道路｜草地（早晨/夜晚）｜Lv.4｜20%<br>46号道路｜草地（早晨/夜晚）｜Lv.5｜5%<br>46号道路｜草地（白天）｜Lv.4｜10%<br>46号道路｜草地（白天）｜Lv.5｜4%<br>4号道路｜草地（夜晚）｜Lv.50｜10%<br>4号道路｜草地（夜晚）｜Lv.55｜10%<br>4号道路｜草地（早晨/白天）｜Lv.55｜5%<br>4号道路｜草地（早晨）｜Lv.50｜30%<br>7号道路｜草地大量出现｜Lv.47<br>7号道路｜草地（早晨）｜Lv.47｜30%<br>7号道路｜草地（早晨）｜Lv.53｜10%<br>7号道路｜草地（白天/夜晚）｜Lv.47｜20%<br>7号道路｜草地（白天）｜Lv.53｜4%<br>9号道路｜草地（夜晚）｜Lv.52｜5%<br>9号道路｜草地（早晨）｜Lv.49｜30%<br>9号道路｜草地（白天/夜晚）｜Lv.49｜20%<br>喇叭芽之塔 2楼｜草地大量出现｜Lv.3<br>喇叭芽之塔 2楼｜草地（夜晚）｜Lv.3｜5%<br>喇叭芽之塔 2楼｜草地（夜晚）｜Lv.5｜5%<br>喇叭芽之塔 2楼｜草地（早晨/白天）｜Lv.3｜35%<br>喇叭芽之塔 2楼｜草地（早晨/白天）｜Lv.4｜35%<br>喇叭芽之塔 2楼｜草地（早晨/白天）｜Lv.5｜25%<br>喇叭芽之塔 2楼｜草地（早晨/白天）｜Lv.6｜5%<br>喇叭芽之塔 3楼｜草地大量出现｜Lv.3<br>喇叭芽之塔 3楼｜草地（夜晚）｜Lv.8｜10%<br>喇叭芽之塔 3楼｜草地（早晨/白天）｜Lv.3｜30%<br>喇叭芽之塔 3楼｜草地（早晨/白天）｜Lv.4｜30%<br>喇叭芽之塔 3楼｜草地（早晨/白天）｜Lv.5｜20%<br>喇叭芽之塔 3楼｜草地（早晨/白天）｜Lv.8｜20%<br>擂钵山 地下1楼｜草地（早晨/夜晚）｜Lv.20｜20%<br>擂钵山 地下1楼｜草地（白天）｜Lv.20｜10%<br>擂钵山（中央房间）｜草地（全天）｜Lv.25｜10%<br>擂钵山（瀑布房间）｜草地（夜晚）｜Lv.25｜10%<br>擂钵山（瀑布房间）｜草地（早晨/白天）｜Lv.25｜14%<br>烧焦塔 1楼｜草地大量出现｜Lv.20<br>烧焦塔 1楼｜草地（夜晚）｜Lv.20｜30%<br>烧焦塔 1楼｜草地（早晨）｜Lv.20｜50%<br>烧焦塔 1楼｜草地（白天）｜Lv.20｜40%<br>烧焦塔 地下1楼｜草地大量出现｜Lv.100<br>烧焦塔 地下1楼｜草地（全天）｜Lv.100｜20%<br>烧焦塔 地下1楼｜草地（全天）｜Lv.19｜10%<br>烧焦塔 地下1楼｜草地（早晨/夜晚）｜Lv.20｜10%<br>烧焦塔 地下1楼｜草地（白天）｜Lv.20｜5%<br>狩猎地带（占位·未使用）｜草地大量出现｜Lv.20<br>狩猎地带（占位·未使用）｜草地（全天）｜Lv.20｜100%<br>连接洞窟 1楼｜草地（夜晚）｜Lv.11｜5%<br>连接洞窟 1楼｜草地（早晨/白天）｜Lv.11｜10%<br>连接洞窟 地下1楼｜草地（全天）｜Lv.11｜5%<br>连接洞窟 地下2楼｜草地（夜晚）｜Lv.30｜4%<br>连接洞窟 地下2楼｜草地（早晨/白天）｜Lv.30｜5%<br>都城瀑布｜草地（全天）｜Lv.45｜5%<br>铃铛塔 10楼｜草地大量出现｜Lv.44<br>铃铛塔 10楼｜草地（夜晚）｜Lv.47｜9%<br>铃铛塔 10楼｜草地（早晨/白天）｜Lv.47｜20%<br>铃铛塔 10楼｜草地（早晨）｜Lv.44｜80%<br>铃铛塔 10楼｜草地（白天）｜Lv.44｜70%<br>铃铛塔 2楼｜草地大量出现｜Lv.40<br>铃铛塔 2楼｜草地（夜晚）｜Lv.40｜4%<br>铃铛塔 2楼｜草地（早晨）｜Lv.40｜99%<br>铃铛塔 2楼｜草地（白天）｜Lv.40｜59%<br>铃铛塔 3楼｜草地大量出现｜Lv.40<br>铃铛塔 3楼｜草地（夜晚）｜Lv.40｜4%<br>铃铛塔 3楼｜草地（早晨）｜Lv.40｜99%<br>铃铛塔 3楼｜草地（白天）｜Lv.40｜84%<br>铃铛塔 4楼｜草地大量出现｜Lv.40<br>铃铛塔 4楼｜草地（夜晚）｜Lv.45｜4%<br>铃铛塔 4楼｜草地（早晨/白天）｜Lv.45｜19%<br>铃铛塔 4楼｜草地（早晨）｜Lv.40｜80%<br>铃铛塔 4楼｜草地（白天）｜Lv.40｜70%<br>铃铛塔 5楼｜草地大量出现｜Lv.40<br>铃铛塔 5楼｜草地（夜晚）｜Lv.45｜9%<br>铃铛塔 5楼｜草地（早晨/白天）｜Lv.45｜19%<br>铃铛塔 5楼｜草地（早晨）｜Lv.40｜80%<br>铃铛塔 5楼｜草地（白天）｜Lv.40｜70%<br>铃铛塔 6楼｜草地大量出现｜Lv.40<br>铃铛塔 6楼｜草地（夜晚）｜Lv.45｜9%<br>铃铛塔 6楼｜草地（早晨/白天）｜Lv.45｜19%<br>铃铛塔 6楼｜草地（早晨）｜Lv.40｜80%<br>铃铛塔 6楼｜草地（白天）｜Lv.40｜70%<br>铃铛塔 7楼｜草地大量出现｜Lv.40<br>铃铛塔 7楼｜草地（夜晚）｜Lv.40｜9%<br>铃铛塔 7楼｜草地（早晨）｜Lv.40｜99%<br>铃铛塔 7楼｜草地（白天）｜Lv.40｜89%<br>铃铛塔 8楼｜草地大量出现｜Lv.40<br>铃铛塔 8楼｜草地（夜晚）｜Lv.42｜5%<br>铃铛塔 8楼｜草地（早晨/白天）｜Lv.40｜30%<br>铃铛塔 8楼｜草地（早晨/白天）｜Lv.41｜30%<br>铃铛塔 8楼｜草地（早晨/白天）｜Lv.44｜4%<br>铃铛塔 8楼｜草地（早晨）｜Lv.42｜30%<br>铃铛塔 8楼｜草地（早晨）｜Lv.43｜5%<br>铃铛塔 8楼｜草地（白天/夜晚）｜Lv.43｜4%<br>铃铛塔 8楼｜草地（白天）｜Lv.42｜15%<br>铃铛塔 9楼｜草地大量出现｜Lv.42<br>铃铛塔 9楼｜草地（夜晚）｜Lv.42｜14%<br>铃铛塔 9楼｜草地（早晨/白天）｜Lv.42｜99%</td>
        </tr>
        <tr>
            <td>20</td>
            <td><img src="https://www.serebii.net/pokemon/art/020.png"></td>
            <td>拉达</td>
            <td>10号道路｜草地（全天）｜Lv.46｜10%<br>10号道路｜草地（夜晚）｜Lv.54｜1%<br>10号道路｜草地（早晨）｜Lv.54｜5%<br>26号道路｜草地（夜晚）｜Lv.42｜20%<br>26号道路｜草地（早晨/夜晚）｜Lv.45｜5%<br>26号道路｜草地（白天）｜Lv.45｜4%<br>27号道路｜草地（全天）｜Lv.42｜30%<br>27号道路｜草地（全天）｜Lv.45｜10%<br>38号道路｜草地（早晨）｜Lv.18｜20%<br>39号道路｜草地（早晨/白天）｜Lv.19｜20%<br>47号道路｜草地（早晨/白天）｜Lv.41｜4%<br>7号道路｜草地（全天）｜Lv.53｜5%<br>9号道路｜草地（全天）｜Lv.52｜5%<br>擂钵山 地下1楼｜草地（全天）｜Lv.22｜5%<br>擂钵山（瀑布上方房间）｜草地（早晨）｜Lv.43｜10%<br>擂钵山（瀑布上方房间）｜草地（白天/夜晚）｜Lv.43｜5%<br>烧焦塔 1楼｜草地（全天）｜Lv.20｜5%<br>连接洞窟 地下2楼｜草地（全天）｜Lv.28｜30%<br>都城瀑布｜草地（全天）｜Lv.40｜30%<br>进化｜由小拉达升级（等级 20）</td>
        </tr>
        <tr>
            <td>21</td>
            <td><img src="https://www.serebii.net/pokemon/art/021.png"></td>
            <td>烈雀</td>
            <td>10号道路｜草地大量出现｜Lv.48<br>10号道路｜草地（早晨/白天）｜Lv.46｜10%<br>10号道路｜草地（早晨/白天）｜Lv.48｜20%<br>22号道路｜草地（早晨/白天）｜Lv.53｜30%<br>22号道路｜草地（早晨）｜Lv.55｜20%<br>31号道路｜草地（夜晚）｜Lv.4｜10%<br>33号道路｜草地（早晨/白天）｜Lv.9｜10%<br>3号道路｜草地（早晨/白天）｜Lv.51｜30%<br>3号道路｜草地（早晨/白天）｜Lv.56｜5%<br>42号道路｜草地（早晨/白天）｜Lv.24｜10%<br>42号道路｜草地（早晨）｜Lv.20｜20%<br>42号道路｜草地（白天）｜Lv.20｜10%<br>46号道路｜草地（早晨）｜Lv.4｜30%<br>46号道路｜草地（早晨）｜Lv.5｜5%<br>46号道路｜草地（白天）｜Lv.4｜20%<br>46号道路｜草地（白天）｜Lv.5｜4%<br>47号道路｜草地（全天）｜Lv.41｜5%<br>4号道路｜草地大量出现｜Lv.50<br>4号道路｜草地（早晨/白天）｜Lv.55｜5%<br>4号道路｜草地（早晨）｜Lv.50｜40%<br>4号道路｜草地（白天/夜晚）｜Lv.50｜30%<br>7号道路｜草地（早晨/白天）｜Lv.47｜30%<br>9号道路｜草地（早晨/白天）｜Lv.49｜10%</td>
        </tr>
        <tr>
            <td>22</td>
            <td><img src="https://www.serebii.net/pokemon/art/022.png"></td>
            <td>大嘴雀</td>
            <td>10号道路｜草地（早晨/白天）｜Lv.54｜5%<br>16号道路｜草地（早晨/白天）｜Lv.47｜20%<br>16号道路｜草地（早晨/白天）｜Lv.52｜10%<br>17号道路｜草地大量出现｜Lv.50<br>17号道路｜草地（早晨/白天）｜Lv.50｜30%<br>17号道路｜草地（早晨/白天）｜Lv.55｜10%<br>18号道路｜草地（早晨/白天）｜Lv.50｜20%<br>18号道路｜草地（早晨）｜Lv.55｜10%<br>18号道路｜草地（白天）｜Lv.55｜5%<br>22号道路｜草地（早晨/白天）｜Lv.57｜5%<br>47号道路｜草地（全天）｜Lv.44｜4%<br>48号道路｜草地（全天）｜Lv.21｜10%<br>9号道路｜草地（早晨/白天）｜Lv.52｜5%<br>白银山（外部·宝可梦中心附近）｜草地（夜晚）｜Lv.65｜10%<br>进化｜由烈雀升级（等级 20）</td>
        </tr>
        <tr>
            <td>23</td>
            <td><img src="https://www.serebii.net/pokemon/art/023.png"></td>
            <td>阿柏蛇</td>
            <td>白银山 1楼｜草地（夜晚）｜Lv.65｜10%</td>
        </tr>
        <tr>
            <td>24</td>
            <td><img src="https://www.serebii.net/pokemon/art/024.png"></td>
            <td>阿柏怪</td>
            <td>白银山 1楼｜草地（白天）｜Lv.65｜10%<br>进化｜由阿柏蛇升级（等级 22）</td>
        </tr>
        <tr>
            <td>25</td>
            <td><img src="https://www.serebii.net/pokemon/art/025.png"></td>
            <td>皮卡丘</td>
            <td>29号道路｜草地（夜晚）｜Lv.3｜20%<br>常磐森林｜草地（夜晚）｜Lv.60｜4%<br>常磐森林｜草地（早晨/白天）｜Lv.60｜5%<br>进化｜由皮丘亲密度</td>
        </tr>
        <tr>
            <td>26</td>
            <td><img src="https://www.serebii.net/pokemon/art/026.png"></td>
            <td>雷丘</td>
            <td>47号道路｜草地（白天）｜Lv.42｜10%<br>进化｜由皮卡丘使用道具（雷之石）</td>
        </tr>
        <tr>
            <td>27</td>
            <td><img src="https://www.serebii.net/pokemon/art/027.png"></td>
            <td>穿山鼠</td>
            <td>地鼠洞穴｜草地（白天）｜Lv.50｜20%<br>月见山 1楼｜草地（全天）｜Lv.50｜20%<br>月见山 2楼｜草地（全天）｜Lv.50｜20%<br>连接洞窟 1楼｜草地（全天）｜Lv.8｜30%<br>连接洞窟 地下1楼｜草地（全天）｜Lv.9｜30%</td>
        </tr>
        <tr>
            <td>28</td>
            <td><img src="https://www.serebii.net/pokemon/art/028.png"></td>
            <td>穿山王</td>
            <td>26号道路｜草地（早晨）｜Lv.42｜30%<br>26号道路｜草地（白天/夜晚）｜Lv.42｜20%<br>27号道路｜草地（早晨/夜晚）｜Lv.45｜4%<br>27号道路｜草地（白天）｜Lv.45｜5%<br>地鼠洞穴｜草地（白天）｜Lv.50｜20%<br>月见山 1楼｜草地（全天）｜Lv.55｜5%<br>月见山 2楼｜草地（全天）｜Lv.55｜5%<br>进化｜由穿山鼠升级（等级 22）</td>
        </tr>
        <tr>
            <td>29</td>
            <td><img src="https://www.serebii.net/pokemon/art/029.png"></td>
            <td>尼多兰</td>
            <td>35号道路｜草地（全天）｜Lv.15｜30%<br>36号道路｜草地（全天）｜Lv.15｜30%</td>
        </tr>
        <tr>
            <td>30</td>
            <td><img src="https://www.serebii.net/pokemon/art/030.png"></td>
            <td>尼多娜</td>
            <td>13号道路｜草地（早晨）｜Lv.50｜30%<br>13号道路｜草地（白天）｜Lv.50｜20%<br>14号道路｜草地大量出现｜Lv.53<br>14号道路｜草地（早晨）｜Lv.53｜30%<br>14号道路｜草地（白天/夜晚）｜Lv.53｜20%<br>15号道路｜草地大量出现｜Lv.53<br>15号道路｜草地（夜晚）｜Lv.53｜20%<br>15号道路｜草地（早晨/白天）｜Lv.53｜30%<br>42号道路｜草地（白天）｜Lv.20｜10%<br>进化｜由尼多兰升级（等级 16）</td>
        </tr>
        <tr>
            <td>31</td>
            <td><img src="https://www.serebii.net/pokemon/art/031.png"></td>
            <td>尼多后</td>
            <td>华蓝洞窟 地下1楼｜草地（白天）｜Lv.65｜4%<br>华蓝洞窟 地下1楼｜草地（白天）｜Lv.75｜1%<br>进化｜由尼多娜使用道具（月之石）</td>
        </tr>
        <tr>
            <td>32</td>
            <td><img src="https://www.serebii.net/pokemon/art/032.png"></td>
            <td>尼多朗</td>
            <td>35号道路｜草地（全天）｜Lv.15｜30%<br>36号道路｜草地大量出现｜Lv.15<br>36号道路｜草地（全天）｜Lv.15｜30%</td>
        </tr>
        <tr>
            <td>33</td>
            <td><img src="https://www.serebii.net/pokemon/art/033.png"></td>
            <td>尼多力诺</td>
            <td>13号道路｜草地（夜晚）｜Lv.50｜20%<br>13号道路｜草地（早晨）｜Lv.50｜30%<br>13号道路｜草地（白天）｜Lv.50｜10%<br>14号道路｜草地（早晨/夜晚）｜Lv.53｜30%<br>14号道路｜草地（白天）｜Lv.53｜20%<br>15号道路｜草地（夜晚）｜Lv.53｜10%<br>15号道路｜草地（早晨）｜Lv.53｜30%<br>15号道路｜草地（白天）｜Lv.53｜20%<br>21号道路｜草地（白天）｜Lv.55｜10%<br>进化｜由尼多朗升级（等级 16）</td>
        </tr>
        <tr>
            <td>34</td>
            <td><img src="https://www.serebii.net/pokemon/art/034.png"></td>
            <td>尼多王</td>
            <td>21号道路｜草地（夜晚）｜Lv.55｜10%<br>进化｜由尼多力诺使用道具（月之石）</td>
        </tr>
        <tr>
            <td>35</td>
            <td><img src="https://www.serebii.net/pokemon/art/035.png"></td>
            <td>皮皮*</td>
            <td>18号道路｜草地（夜晚）｜Lv.50｜10%<br>月见山 1楼｜草地（全天）｜Lv.55｜4%<br>月见山 2楼｜草地（全天）｜Lv.55｜4%<br>进化｜由皮宝宝*亲密度</td>
        </tr>
        <tr>
            <td>36</td>
            <td><img src="https://www.serebii.net/pokemon/art/036.png"></td>
            <td>皮可西*</td>
            <td>18号道路｜草地（夜晚）｜Lv.50｜10%<br>进化｜由皮皮*使用道具（月之石）</td>
        </tr>
        <tr>
            <td>37</td>
            <td><img src="https://www.serebii.net/pokemon/art/037.png"></td>
            <td>六尾</td>
            <td>11号道路｜草地（白天）｜Lv.51｜5%<br>36号道路｜草地（夜晚）｜Lv.15｜20%<br>36号道路｜草地（早晨/白天）｜Lv.15｜10%<br>36号道路｜草地（白天）｜Lv.18｜5%<br>37号道路｜草地（全天）｜Lv.14｜20%</td>
        </tr>
        <tr>
            <td>38</td>
            <td><img src="https://www.serebii.net/pokemon/art/038.png"></td>
            <td>九尾</td>
            <td>17号道路｜草地（夜晚）｜Lv.50｜10%<br>进化｜由六尾使用道具（火之石）</td>
        </tr>
        <tr>
            <td>39</td>
            <td><img src="https://www.serebii.net/pokemon/art/039.png"></td>
            <td>胖丁*</td>
            <td>17号道路｜草地（夜晚）｜Lv.50｜10%<br>3号道路｜草地（全天）｜Lv.56｜10%<br>4号道路｜草地（全天）｜Lv.55｜10%<br>进化｜由宝宝丁*亲密度</td>
        </tr>
        <tr>
            <td>40</td>
            <td><img src="https://www.serebii.net/pokemon/art/040.png"></td>
            <td>胖可丁*</td>
            <td>16号道路｜草地（夜晚）｜Lv.48｜10%<br>进化｜由胖丁*使用道具（月之石）</td>
        </tr>
        <tr>
            <td>41</td>
            <td><img src="https://www.serebii.net/pokemon/art/041.png"></td>
            <td>超音蝠</td>
            <td>16号道路｜草地（夜晚）｜Lv.48｜20%<br>32号道路｜草地（早晨/夜晚）｜Lv.10｜5%<br>33号道路｜草地（夜晚）｜Lv.9｜20%<br>33号道路｜草地（早晨）｜Lv.11｜5%<br>3号道路｜草地（夜晚）｜Lv.51｜20%<br>42号道路｜草地（夜晚）｜Lv.20｜10%<br>4号道路｜草地（夜晚）｜Lv.50｜10%<br>冰雪小径 1楼｜草地（夜晚）｜Lv.42｜4%<br>冰雪小径 1楼｜草地（早晨）｜Lv.42｜5%<br>冰雪小径 地下1楼｜草地（夜晚）｜Lv.42｜4%<br>冰雪小径 地下1楼｜草地（早晨）｜Lv.42｜5%<br>冰雪小径 地下2楼｜草地（早晨/夜晚）｜Lv.42｜5%<br>冰雪小径 地下3楼｜草地（早晨/夜晚）｜Lv.42｜5%<br>双子岛 1楼｜草地大量出现｜Lv.57<br>双子岛 1楼｜草地（全天）｜Lv.57｜20%<br>双子岛 1楼｜草地（全天）｜Lv.61｜10%<br>双子岛 地下1楼｜草地（全天）｜Lv.61｜5%<br>双子岛 地下2楼｜草地（全天）｜Lv.65｜10%<br>双子岛 地下3楼｜草地（全天）｜Lv.62｜10%<br>呆呆兽之井 1楼｜草地大量出现｜Lv.7<br>呆呆兽之井 1楼｜草地（全天）｜Lv.6｜10%<br>呆呆兽之井 1楼｜草地（夜晚）｜Lv.7｜60%<br>呆呆兽之井 1楼｜草地（夜晚）｜Lv.9｜4%<br>呆呆兽之井 1楼｜草地（早晨/白天）｜Lv.7｜70%<br>呆呆兽之井 1楼｜草地（早晨/白天）｜Lv.9｜5%<br>呆呆兽之井 地下2楼｜草地大量出现｜Lv.28<br>呆呆兽之井 地下2楼｜草地（夜晚）｜Lv.28｜70%<br>呆呆兽之井 地下2楼｜草地（早晨/白天）｜Lv.28｜80%<br>岩山隧道 1楼｜草地（全天）｜Lv.53｜10%<br>岩山隧道 地下1楼｜草地（全天）｜Lv.55｜10%<br>擂钵山 地下1楼｜草地大量出现｜Lv.18<br>擂钵山 地下1楼｜草地（全天）｜Lv.20｜10%<br>擂钵山 地下1楼｜草地（早晨/夜晚）｜Lv.18｜50%<br>擂钵山 地下1楼｜草地（白天）｜Lv.18｜40%<br>擂钵山（中央房间）｜草地（全天）｜Lv.25｜5%<br>擂钵山（瀑布房间）｜草地（早晨）｜Lv.20｜60%<br>擂钵山（瀑布房间）｜草地（白天/夜晚）｜Lv.20｜40%<br>断崖洞窟｜草地（夜晚）｜Lv.34｜5%<br>月见山 1楼｜草地大量出现｜Lv.50<br>月见山 1楼｜草地（早晨/夜晚）｜Lv.50｜30%<br>月见山 1楼｜草地（白天）｜Lv.50｜10%<br>月见山 2楼｜草地大量出现｜Lv.50<br>月见山 2楼｜草地（全天）｜Lv.50｜30%<br>栎树林｜草地（夜晚）｜Lv.8｜10%<br>栎树林｜草地（夜晚）｜Lv.9｜4%<br>栎树林｜草地（早晨/白天）｜Lv.9｜5%<br>漩涡岛 1楼｜草地（早晨）｜Lv.40｜30%<br>漩涡岛 1楼｜草地（白天/夜晚）｜Lv.40｜20%<br>漩涡岛 地下1楼｜草地（全天）｜Lv.43｜30%<br>漩涡岛 地下2楼｜草地（全天）｜Lv.43｜30%<br>漩涡岛 地下3楼（俯瞰洛奇亚房间的岩架）｜草地（全天）｜Lv.42｜20%<br>漩涡岛 地下3楼（俯瞰洛奇亚房间的岩架）｜草地（全天）｜Lv.44｜10%<br>烧焦塔 1楼｜草地（夜晚）｜Lv.20｜5%<br>烧焦塔 1楼｜草地（早晨/白天）｜Lv.20｜10%<br>烧焦塔 地下1楼｜草地（全天）｜Lv.20｜5%<br>连接洞窟 1楼｜草地（早晨）｜Lv.11｜5%<br>连接洞窟 1楼｜草地（早晨）｜Lv.8｜20%<br>连接洞窟 1楼｜草地（白天/夜晚）｜Lv.11｜4%<br>连接洞窟 1楼｜草地（白天/夜晚）｜Lv.8｜10%<br>连接洞窟 地下1楼｜草地（全天）｜Lv.9｜10%<br>连接洞窟 地下1楼｜草地（夜晚）｜Lv.11｜4%<br>连接洞窟 地下1楼｜草地（早晨/白天）｜Lv.11｜5%<br>连接洞窟 地下2楼｜草地大量出现｜Lv.28<br>连接洞窟 地下2楼｜草地（早晨/夜晚）｜Lv.28｜30%<br>连接洞窟 地下2楼｜草地（白天）｜Lv.28｜20%<br>都城瀑布｜草地大量出现｜Lv.40<br>都城瀑布｜草地（全天）｜Lv.40｜30%<br>黑暗洞穴（31号道路入口）｜草地（全天）｜Lv.4｜30%<br>黑暗洞穴（31号道路入口）｜草地（早晨/白天）｜Lv.5｜9%<br>黑暗洞穴（45号道路入口）｜草地（全天）｜Lv.43｜30%</td>
        </tr>
        <tr>
            <td>42</td>
            <td><img src="https://www.serebii.net/pokemon/art/042.png"></td>
            <td>大嘴蝠</td>
            <td>17号道路｜草地（夜晚）｜Lv.50｜20%<br>冠军之路 1楼｜草地（全天）｜Lv.44｜20%<br>冠军之路 1楼｜草地（全天）｜Lv.45｜10%<br>冠军之路 2楼｜草地（全天）｜Lv.45｜30%<br>冠军之路 3楼｜草地（全天）｜Lv.45｜30%<br>冰雪小径 1楼｜草地（全天）｜Lv.37｜20%<br>冰雪小径 1楼｜草地（早晨）｜Lv.40｜10%<br>冰雪小径 地下1楼｜草地（全天）｜Lv.37｜20%<br>冰雪小径 地下1楼｜草地（全天）｜Lv.40｜10%<br>冰雪小径 地下2楼｜草地（全天）｜Lv.37｜20%<br>冰雪小径 地下2楼｜草地（早晨）｜Lv.40｜10%<br>冰雪小径 地下3楼｜草地（全天）｜Lv.40｜30%<br>华蓝洞窟 1楼｜草地大量出现｜Lv.55<br>华蓝洞窟 1楼｜草地（夜晚）｜Lv.55｜20%<br>华蓝洞窟 1楼｜草地（早晨）｜Lv.55｜10%<br>华蓝洞窟 地下1楼｜草地（全天）｜Lv.57｜10%<br>华蓝洞窟 地下1楼｜草地（夜晚）｜Lv.75｜4%<br>华蓝洞窟 地下2楼｜草地（全天）｜Lv.47｜10%<br>双子岛 1楼｜草地（全天）｜Lv.57｜20%<br>双子岛 1楼｜草地（早晨）｜Lv.60｜10%<br>双子岛 地下1楼｜草地（全天）｜Lv.57｜20%<br>双子岛 地下1楼｜草地（全天）｜Lv.60｜10%<br>双子岛 地下2楼｜草地（全天）｜Lv.57｜20%<br>双子岛 地下2楼｜草地（全天）｜Lv.60｜10%<br>双子岛 地下3楼｜草地（全天）｜Lv.58｜20%<br>双子岛 地下3楼｜草地（全天）｜Lv.60｜10%<br>双子岛 地下4楼｜草地（全天）｜Lv.60｜20%<br>双子岛 地下4楼｜草地（夜晚）｜Lv.65｜5%<br>双子岛 地下4楼｜草地（早晨/白天）｜Lv.65｜10%<br>呆呆兽之井 地下2楼｜草地（夜晚）｜Lv.30｜4%<br>呆呆兽之井 地下2楼｜草地（早晨/白天）｜Lv.30｜5%<br>擂钵山（瀑布上方房间）｜草地（全天）｜Lv.43｜5%<br>断崖洞窟｜草地大量出现｜Lv.32<br>断崖洞窟｜草地（夜晚）｜Lv.34｜4%<br>断崖洞窟｜草地（早晨/白天）｜Lv.32｜20%<br>漩涡岛 1楼｜草地（全天）｜Lv.45｜5%<br>漩涡岛 地下1楼｜草地（全天）｜Lv.45｜5%<br>漩涡岛 地下2楼｜草地（全天）｜Lv.43｜4%<br>漩涡岛 地下2楼｜草地（全天）｜Lv.45｜1%<br>漩涡岛 地下3楼（俯瞰洛奇亚房间的岩架）｜草地（全天）｜Lv.42｜4%<br>漩涡岛 地下3楼（俯瞰洛奇亚房间的岩架）｜草地（全天）｜Lv.45｜1%<br>白银山 1楼｜草地（全天）｜Lv.70｜5%<br>白银山 3楼｜草地（全天）｜Lv.76｜4%<br>白银山 4楼｜草地（早晨）｜Lv.84｜5%<br>白银山 4楼｜草地（白天/夜晚）｜Lv.84｜4%<br>白银山（山腰）｜草地大量出现｜Lv.67<br>白银山（山腰）｜草地（夜晚）｜Lv.67｜20%<br>白银山（山腰）｜草地（早晨/白天）｜Lv.67｜30%<br>白银山（山腰）｜草地（早晨）｜Lv.68｜10%<br>白银山（山顶雪地）｜草地（全天）｜Lv.71｜5%<br>白银山（火焰鸟房间）｜草地（全天）｜Lv.75｜4%<br>白银山（达人带房间）｜草地（全天）｜Lv.73｜4%<br>连接洞窟 地下2楼｜草地（全天）｜Lv.28｜10%<br>都城瀑布｜草地（全天）｜Lv.40｜20%<br>黑暗洞穴（45号道路入口）｜草地（全天）｜Lv.43｜5%<br>进化｜由超音蝠升级（等级 22）</td>
        </tr>
        <tr>
            <td>43</td>
            <td><img src="https://www.serebii.net/pokemon/art/043.png"></td>
            <td>走路草</td>
            <td>24号道路｜草地（夜晚）｜Lv.50｜30%<br>25号道路｜草地（夜晚）｜Lv.50｜30%<br>5号道路｜草地（夜晚）｜Lv.48｜30%<br>5号道路｜草地（夜晚）｜Lv.50｜10%<br>6号道路｜草地（夜晚）｜Lv.43｜40%<br>常磐森林｜草地（夜晚）｜Lv.50｜20%<br>栎树林｜草地（夜晚）｜Lv.8｜20%</td>
        </tr>
        <tr>
            <td>44</td>
            <td><img src="https://www.serebii.net/pokemon/art/044.png"></td>
            <td>臭臭花</td>
            <td>21号道路｜草地（夜晚）｜Lv.55｜10%<br>47号道路｜草地（全天）｜Lv.42｜5%<br>48号道路｜草地（全天）｜Lv.22｜10%<br>48号道路｜草地（早晨）｜Lv.24｜10%<br>5号道路｜草地（夜晚）｜Lv.55｜10%<br>进化｜由走路草升级（等级 21）</td>
        </tr>
        <tr>
            <td>45</td>
            <td><img src="https://www.serebii.net/pokemon/art/045.png"></td>
            <td>霸王花</td>
            <td>21号道路｜草地（白天）｜Lv.55｜10%<br>21号道路｜草地（白天）｜Lv.60｜5%<br>进化｜由臭臭花使用道具（叶之石）</td>
        </tr>
        <tr>
            <td>46</td>
            <td><img src="https://www.serebii.net/pokemon/art/046.png"></td>
            <td>派拉斯</td>
            <td>18号道路｜草地（白天）｜Lv.50｜10%<br>月见山 1楼｜草地（全天）｜Lv.55｜10%<br>月见山 2楼｜草地（全天）｜Lv.55｜10%<br>栎树林｜草地（早晨/夜晚）｜Lv.9｜14%<br>栎树林｜草地（白天）｜Lv.9｜4%</td>
        </tr>
        <tr>
            <td>47</td>
            <td><img src="https://www.serebii.net/pokemon/art/047.png"></td>
            <td>派拉斯特</td>
            <td>18号道路｜草地（夜晚）｜Lv.50｜10%<br>华蓝洞窟 1楼｜草地（夜晚）｜Lv.60｜10%<br>华蓝洞窟 1楼｜草地（早晨/白天）｜Lv.55｜20%<br>华蓝洞窟 地下1楼｜草地（全天）｜Lv.57｜20%<br>华蓝洞窟 地下2楼｜草地（全天）｜Lv.45｜20%<br>华蓝洞窟 地下2楼｜草地（全天）｜Lv.47｜5%<br>进化｜由派拉斯升级（等级 24）</td>
        </tr>
        <tr>
            <td>48</td>
            <td><img src="https://www.serebii.net/pokemon/art/048.png"></td>
            <td>毛球</td>
            <td>13号道路｜草地（白天）｜Lv.50｜10%<br>24号道路｜草地（夜晚）｜Lv.50｜20%<br>24号道路｜草地（早晨）｜Lv.55｜5%<br>25号道路｜草地（早晨/夜晚）｜Lv.50｜20%<br>43号道路｜草地（夜晚）｜Lv.24｜9%<br>43号道路｜草地（早晨）｜Lv.24｜5%</td>
        </tr>
        <tr>
            <td>49</td>
            <td><img src="https://www.serebii.net/pokemon/art/049.png"></td>
            <td>摩鲁蛾</td>
            <td>13号道路｜草地（夜晚）｜Lv.50｜10%<br>24号道路｜草地（夜晚）｜Lv.55｜5%<br>25号道路｜草地（夜晚）｜Lv.50｜20%<br>进化｜由毛球升级（等级 31）</td>
        </tr>
        <tr>
            <td>50</td>
            <td><img src="https://www.serebii.net/pokemon/art/050.png"></td>
            <td>地鼠</td>
            <td>48号道路｜草地（全天）｜Lv.20｜4%<br>地鼠洞穴｜草地大量出现｜Lv.50<br>地鼠洞穴｜草地（全天）｜Lv.55｜5%<br>地鼠洞穴｜草地（夜晚）｜Lv.50｜40%<br>地鼠洞穴｜草地（早晨）｜Lv.50｜60%<br>地鼠洞穴｜草地（白天）｜Lv.50｜30%<br>枯叶市｜碎岩｜Lv.24–37｜90%</td>
        </tr>
        <tr>
            <td>51</td>
            <td><img src="https://www.serebii.net/pokemon/art/051.png"></td>
            <td>三地鼠</td>
            <td>地鼠洞穴｜草地（夜晚）｜Lv.55｜9%<br>地鼠洞穴｜草地（早晨/白天）｜Lv.55｜10%<br>进化｜由地鼠升级（等级 26）</td>
        </tr>
        <tr>
            <td>52</td>
            <td><img src="https://www.serebii.net/pokemon/art/052.png"></td>
            <td>喵喵</td>
            <td>25号道路｜草地（白天）｜Lv.50｜10%<br>38号道路｜草地（全天）｜Lv.18｜10%<br>38号道路｜草地（全天）｜Lv.20｜5%<br>39号道路｜草地（全天）｜Lv.20｜5%</td>
        </tr>
        <tr>
            <td>53</td>
            <td><img src="https://www.serebii.net/pokemon/art/053.png"></td>
            <td>猫老大</td>
            <td>华蓝洞窟 1楼｜草地（夜晚）｜Lv.55｜20%<br>进化｜由喵喵升级（等级 28）</td>
        </tr>
        <tr>
            <td>54</td>
            <td><img src="https://www.serebii.net/pokemon/art/054.png"></td>
            <td>可达鸭</td>
            <td>35号道路｜冲浪大量出现｜Lv.15–40<br>35号道路｜冲浪｜Lv.15–40｜60%<br>6号道路｜冲浪大量出现｜Lv.10–50<br>6号道路｜冲浪｜Lv.10–50｜60%<br>6号道路｜冲浪｜Lv.5–50｜30%<br>华蓝洞窟 1楼｜冲浪｜Lv.40–50｜60%<br>华蓝洞窟 地下1楼｜冲浪｜Lv.40–60｜60%<br>华蓝洞窟 地下2楼｜冲浪｜Lv.35｜30%<br>华蓝洞窟 地下2楼｜冲浪｜Lv.40｜60%<br>双子岛 1楼｜草地（全天）｜Lv.57｜10%<br>双子岛 1楼｜草地（全天）｜Lv.60｜10%<br>双子岛 1楼｜草地（全天）｜Lv.61｜10%<br>双子岛 地下1楼｜草地（全天）｜Lv.57｜10%<br>双子岛 地下1楼｜草地（全天）｜Lv.61｜6%<br>双子岛 地下2楼｜草地（全天）｜Lv.57｜10%<br>双子岛 地下2楼｜草地（全天）｜Lv.65｜6%<br>双子岛 地下3楼｜草地（全天）｜Lv.58｜10%<br>双子岛 地下3楼｜草地（全天）｜Lv.62｜1%<br>双子岛 地下4楼｜好钓竿｜Lv.20｜40%<br>双子岛 地下4楼｜草地（全天）｜Lv.60｜10%<br>常磐森林｜草地（夜晚）｜Lv.55｜10%<br>栎树林｜冲浪大量出现｜Lv.10–40<br>栎树林｜冲浪｜Lv.10–40｜60%</td>
        </tr>
        <tr>
            <td>55</td>
            <td><img src="https://www.serebii.net/pokemon/art/055.png"></td>
            <td>哥达鸭</td>
            <td>35号道路｜冲浪｜Lv.15–40｜4%<br>6号道路｜冲浪｜Lv.10–50｜5%<br>华蓝洞窟 1楼｜冲浪｜Lv.40–50｜5%<br>华蓝洞窟 地下1楼｜冲浪｜Lv.50–60｜5%<br>华蓝洞窟 地下1楼｜草地（夜晚）｜Lv.65｜4%<br>华蓝洞窟 地下1楼｜草地（夜晚）｜Lv.75｜1%<br>华蓝洞窟 地下2楼｜冲浪｜Lv.40｜10%<br>双子岛 1楼｜草地（全天）｜Lv.60｜10%<br>双子岛 地下1楼｜草地（全天）｜Lv.61｜4%<br>双子岛 地下2楼｜草地（全天）｜Lv.60｜10%<br>双子岛 地下2楼｜草地（全天）｜Lv.65｜4%<br>双子岛 地下3楼｜草地（全天）｜Lv.60｜10%<br>双子岛 地下3楼｜草地（全天）｜Lv.62｜4%<br>双子岛 地下4楼｜草地（全天）｜Lv.60｜10%<br>双子岛 地下4楼｜草地（早晨/白天）｜Lv.65｜4%<br>栎树林｜冲浪｜Lv.10–40｜5%<br>白银山 3楼｜草地（全天）｜Lv.75｜10%<br>白银山 4楼｜草地（全天）｜Lv.77｜20%<br>白银山 4楼｜草地（全天）｜Lv.80｜10%<br>白银山（山腰）｜草地（夜晚）｜Lv.72｜4%<br>白银山（山腰）｜草地（早晨/白天）｜Lv.72｜5%<br>白银山（山顶雪地）｜草地（全天）｜Lv.66｜20%<br>白银山（山顶雪地）｜草地（早晨）｜Lv.68｜10%<br>白银山（火焰鸟房间）｜草地（全天）｜Lv.74｜10%<br>白银山（达人带房间）｜草地（全天）｜Lv.68｜20%<br>进化｜由可达鸭升级（等级 33）</td>
        </tr>
        <tr>
            <td>56</td>
            <td><img src="https://www.serebii.net/pokemon/art/056.png"></td>
            <td>猴怪</td>
            <td>25号道路｜草地（白天）｜Lv.50｜10%<br>42号道路｜草地大量出现｜Lv.19<br>42号道路｜草地（夜晚）｜Lv.19｜10%<br>42号道路｜草地（早晨）｜Lv.19｜30%<br>42号道路｜草地（白天）｜Lv.19｜20%<br>9号道路｜草地（夜晚）｜Lv.49｜20%<br>9号道路｜草地（早晨/白天）｜Lv.49｜30%</td>
        </tr>
        <tr>
            <td>57</td>
            <td><img src="https://www.serebii.net/pokemon/art/057.png"></td>
            <td>火暴猴</td>
            <td>21号道路｜草地（白天）｜Lv.55｜20%<br>9号道路｜草地（全天）｜Lv.52｜5%<br>华蓝洞窟 1楼｜草地（夜晚）｜Lv.60｜4%<br>华蓝洞窟 1楼｜草地（早晨/白天）｜Lv.60｜14%<br>进化｜由猴怪升级（等级 28）</td>
        </tr>
        <tr>
            <td>58</td>
            <td><img src="https://www.serebii.net/pokemon/art/058.png"></td>
            <td>卡蒂狗</td>
            <td>21号道路｜草地（白天）｜Lv.55｜10%<br>36号道路｜草地（全天）｜Lv.18｜10%<br>37号道路｜草地（早晨/夜晚）｜Lv.20｜10%<br>37号道路｜草地（白天）｜Lv.20｜15%<br>48号道路｜草地（全天）｜Lv.21｜5%<br>48号道路｜草地（夜晚）｜Lv.25｜20%<br>48号道路｜草地（早晨）｜Lv.22｜4%<br>7号道路｜草地（全天）｜Lv.48｜10%<br>7号道路｜草地（早晨/夜晚）｜Lv.53｜5%<br>7号道路｜草地（白天）｜Lv.53｜10%<br>8号道路｜草地（夜晚）｜Lv.51｜1%<br>8号道路｜草地（早晨/白天）｜Lv.51｜10%</td>
        </tr>
        <tr>
            <td>59</td>
            <td><img src="https://www.serebii.net/pokemon/art/059.png"></td>
            <td>风速狗</td>
            <td>21号道路｜草地（夜晚）｜Lv.55｜10%<br>进化｜由卡蒂狗使用道具（火之石）</td>
        </tr>
        <tr>
            <td>60</td>
            <td><img src="https://www.serebii.net/pokemon/art/060.png"></td>
            <td>蚊香蝌蚪</td>
            <td>21号道路｜冲浪｜Lv.35–50｜5%<br>22号道路｜冲浪大量出现｜Lv.10–50<br>22号道路｜冲浪｜Lv.10–50｜60%<br>22号道路｜厉害钓竿｜Lv.40｜84%<br>22号道路｜好钓竿大量出现｜Lv.20<br>22号道路｜好钓竿｜Lv.20｜60%<br>22号道路｜旧钓竿｜Lv.10｜5%<br>28号道路｜冲浪大量出现｜Lv.40–50<br>28号道路｜冲浪｜Lv.40–50｜60%<br>28号道路｜厉害钓竿｜Lv.40｜84%<br>28号道路｜好钓竿大量出现｜Lv.20<br>28号道路｜好钓竿｜Lv.20｜60%<br>28号道路｜旧钓竿｜Lv.10｜5%<br>30号道路｜冲浪大量出现｜Lv.15–40<br>30号道路｜冲浪｜Lv.15–40｜60%<br>30号道路｜厉害钓竿｜Lv.40｜84%<br>30号道路｜好钓竿大量出现｜Lv.40<br>31号道路｜冲浪大量出现｜Lv.15–50<br>31号道路｜冲浪｜Lv.15–50｜60%<br>31号道路｜厉害钓竿｜Lv.40｜84%<br>31号道路｜好钓竿大量出现｜Lv.40<br>35号道路｜厉害钓竿｜Lv.40｜84%<br>35号道路｜好钓竿大量出现｜Lv.20<br>35号道路｜好钓竿｜Lv.20｜60%<br>35号道路｜旧钓竿｜Lv.10｜5%<br>43号道路｜厉害钓竿｜Lv.40｜84%<br>43号道路｜好钓竿大量出现｜Lv.20<br>43号道路｜好钓竿｜Lv.20｜60%<br>43号道路｜旧钓竿｜Lv.10｜5%<br>44号道路｜冲浪大量出现｜Lv.20–40<br>44号道路｜冲浪｜Lv.20–40｜60%<br>44号道路｜厉害钓竿｜Lv.40｜80%<br>44号道路｜好钓竿大量出现｜Lv.20<br>44号道路｜好钓竿｜Lv.20｜59%<br>44号道路｜旧钓竿｜Lv.10｜5%<br>45号道路｜厉害钓竿｜Lv.40｜84%<br>45号道路｜好钓竿大量出现｜Lv.20<br>45号道路｜好钓竿｜Lv.20｜60%<br>45号道路｜旧钓竿｜Lv.10｜5%<br>6号道路｜厉害钓竿｜Lv.40｜84%<br>6号道路｜好钓竿大量出现｜Lv.20<br>6号道路｜好钓竿｜Lv.20｜60%<br>6号道路｜旧钓竿｜Lv.10｜5%<br>华蓝洞窟 1楼｜冲浪大量出现｜Lv.40–50<br>华蓝洞窟 1楼｜厉害钓竿｜Lv.40｜40%<br>华蓝洞窟 1楼｜好钓竿大量出现｜Lv.40–50<br>华蓝洞窟 地下1楼｜冲浪大量出现｜Lv.40–60<br>华蓝洞窟 地下1楼｜厉害钓竿｜Lv.40｜40%<br>华蓝洞窟 地下1楼｜好钓竿大量出现｜Lv.40<br>华蓝洞窟 地下2楼｜冲浪大量出现｜Lv.40<br>华蓝洞窟 地下2楼｜厉害钓竿｜Lv.40｜40%<br>华蓝洞窟 地下2楼｜好钓竿大量出现｜Lv.20<br>华蓝洞窟 地下2楼｜好钓竿｜Lv.20｜41%<br>常磐市｜冲浪大量出现｜Lv.45–60<br>常磐市｜冲浪｜Lv.45–60｜60%<br>常磐市｜厉害钓竿｜Lv.40｜84%<br>常磐市｜好钓竿大量出现｜Lv.20<br>常磐市｜好钓竿｜Lv.20｜60%<br>常磐市｜旧钓竿｜Lv.10｜5%<br>断崖之门｜厉害钓竿｜Lv.40｜20%<br>断崖之门｜好钓竿｜Lv.20｜5%<br>月见山（外部·皮皮活跃时）｜冲浪大量出现｜Lv.35–40<br>月见山（外部·皮皮活跃时）｜冲浪｜Lv.35–40｜65%<br>月见山（外部·皮皮活跃时）｜厉害钓竿大量出现｜Lv.40<br>月见山（外部·皮皮活跃时）｜厉害钓竿｜Lv.40｜96%<br>月见山（外部·皮皮活跃时）｜好钓竿｜Lv.20｜96%<br>月见山（外部·皮皮活跃时）｜旧钓竿｜Lv.10｜96%<br>月见山（外部）｜冲浪大量出现｜Lv.35–40<br>月见山（外部）｜冲浪｜Lv.35–40｜60%<br>月见山（外部）｜厉害钓竿｜Lv.40｜100%<br>月见山（外部）｜好钓竿大量出现｜Lv.20<br>月见山（外部）｜好钓竿｜Lv.20｜20%<br>栎树林｜厉害钓竿｜Lv.40｜84%<br>栎树林｜好钓竿大量出现｜Lv.20<br>栎树林｜好钓竿｜Lv.20｜60%<br>栎树林｜旧钓竿｜Lv.10｜5%<br>桔梗市｜冲浪大量出现｜Lv.15–40<br>桔梗市｜冲浪｜Lv.15–40｜60%<br>桔梗市｜厉害钓竿｜Lv.40｜84%<br>桔梗市｜好钓竿大量出现｜Lv.20<br>桔梗市｜好钓竿｜Lv.20｜60%<br>烟墨市｜厉害钓竿｜Lv.40｜84%<br>烟墨市｜好钓竿大量出现｜Lv.20<br>烟墨市｜好钓竿｜Lv.20｜60%<br>烟墨市｜旧钓竿｜Lv.10｜5%<br>白银山（外部·宝可梦中心附近）｜冲浪｜Lv.30–40｜5%<br>白银山（外部·宝可梦中心附近）｜厉害钓竿｜Lv.40｜84%<br>白银山（外部·宝可梦中心附近）｜好钓竿大量出现｜Lv.20<br>白银山（外部·宝可梦中心附近）｜好钓竿｜Lv.20｜60%<br>白银山（外部·宝可梦中心附近）｜旧钓竿｜Lv.10｜5%<br>缘朱市｜冲浪大量出现｜Lv.15–40<br>缘朱市｜冲浪｜Lv.15–40｜60%<br>缘朱市｜厉害钓竿｜Lv.40｜84%<br>缘朱市｜好钓竿大量出现｜Lv.20<br>缘朱市｜好钓竿｜Lv.20｜60%<br>缘朱市｜旧钓竿｜Lv.10｜5%<br>阿露福遗迹（外部）｜厉害钓竿｜Lv.40｜84%<br>阿露福遗迹（外部）｜好钓竿大量出现｜Lv.40</td>
        </tr>
        <tr>
            <td>61</td>
            <td><img src="https://www.serebii.net/pokemon/art/061.png"></td>
            <td>蚊香君</td>
            <td>22号道路｜冲浪｜Lv.10–50｜5%<br>24号道路｜冲浪｜Lv.10–55｜5%<br>28号道路｜冲浪｜Lv.40–50｜5%<br>30号道路｜冲浪｜Lv.15–40｜9%<br>31号道路｜冲浪｜Lv.15–50｜4%<br>44号道路｜冲浪｜Lv.20–40｜5%<br>华蓝洞窟 1楼｜厉害钓竿｜Lv.40｜40%<br>华蓝洞窟 地下1楼｜厉害钓竿｜Lv.40｜40%<br>华蓝洞窟 地下2楼｜厉害钓竿｜Lv.40｜40%<br>常磐市｜冲浪｜Lv.45–60｜5%<br>桔梗市｜冲浪｜Lv.15–40｜4%<br>白银山（外部·宝可梦中心附近）｜冲浪大量出现｜Lv.30–40<br>白银山（外部·宝可梦中心附近）｜冲浪｜Lv.30–40｜60%<br>白银山（外部·宝可梦中心附近）｜冲浪｜Lv.48–50｜1%<br>缘朱市｜冲浪｜Lv.15–40｜4%<br>进化｜由蚊香蝌蚪升级（等级 25）</td>
        </tr>
        <tr>
            <td>62</td>
            <td><img src="https://www.serebii.net/pokemon/art/062.png"></td>
            <td>蚊香泳士</td>
            <td>25号道路｜冲浪｜Lv.10–50｜5%<br>华蓝洞窟 1楼｜冲浪｜Lv.40–50｜5%<br>进化｜由蚊香君使用道具（水之石）</td>
        </tr>
        <tr>
            <td>63</td>
            <td><img src="https://www.serebii.net/pokemon/art/063.png"></td>
            <td>凯西</td>
            <td>24号道路｜草地（全天）｜Lv.50｜10%<br>25号道路｜草地（全天）｜Lv.55｜10%<br>34号道路｜草地（全天）｜Lv.14｜10%<br>35号道路｜草地（全天）｜Lv.16｜10%<br>5号道路｜草地（全天）｜Lv.55｜10%<br>6号道路｜草地（全天）｜Lv.49｜10%<br>8号道路｜草地（全天）｜Lv.45｜10%<br>月见山 1楼｜草地（白天）｜Lv.50｜20%</td>
        </tr>
        <tr>
            <td>64</td>
            <td><img src="https://www.serebii.net/pokemon/art/064.png"></td>
            <td>勇基拉</td>
            <td>8号道路｜草地（全天）｜Lv.51｜5%<br>华蓝洞窟 地下1楼｜草地大量出现｜Lv.57<br>华蓝洞窟 地下1楼｜草地（全天）｜Lv.57｜20%<br>华蓝洞窟 地下2楼｜草地大量出现｜Lv.46<br>华蓝洞窟 地下2楼｜草地（全天）｜Lv.46｜20%<br>白银山 1楼｜草地（白天）｜Lv.65｜10%<br>进化｜由凯西升级（等级 16）</td>
        </tr>
        <tr>
            <td>65</td>
            <td><img src="https://www.serebii.net/pokemon/art/065.png"></td>
            <td>胡地</td>
            <td>白银山（山腰）｜草地（白天）｜Lv.68｜10%<br>进化｜由勇基拉升级并学会招式（精神强念）</td>
        </tr>
        <tr>
            <td>66</td>
            <td><img src="https://www.serebii.net/pokemon/art/066.png"></td>
            <td>腕力</td>
            <td>岩山隧道 1楼｜草地（早晨）｜Lv.50｜20%<br>岩山隧道 1楼｜草地（白天/夜晚）｜Lv.50｜10%<br>擂钵山 地下1楼｜草地（全天）｜Lv.22｜10%<br>擂钵山（中央房间）｜草地（全天）｜Lv.20｜30%<br>擂钵山（中央房间）｜草地（全天）｜Lv.25｜5%<br>擂钵山（瀑布上方房间）｜草地（全天）｜Lv.43｜5%<br>擂钵山（瀑布房间）｜草地（全天）｜Lv.20｜10%<br>断崖洞窟｜草地（全天）｜Lv.33｜10%<br>黑暗洞穴（31号道路入口）｜草地（白天）｜Lv.4｜10%</td>
        </tr>
        <tr>
            <td>67</td>
            <td><img src="https://www.serebii.net/pokemon/art/067.png"></td>
            <td>豪力</td>
            <td>45号道路｜草地（夜晚）｜Lv.40｜10%<br>华蓝洞窟 1楼｜草地（夜晚）｜Lv.65｜5%<br>华蓝洞窟 1楼｜草地（早晨/白天）｜Lv.55｜20%<br>华蓝洞窟 1楼｜草地（早晨/白天）｜Lv.65｜4%<br>华蓝洞窟 地下1楼｜草地（全天）｜Lv.60｜10%<br>华蓝洞窟 地下1楼｜草地（早晨）｜Lv.65｜4%<br>华蓝洞窟 地下1楼｜草地（早晨）｜Lv.75｜6%<br>华蓝洞窟 地下1楼｜草地（白天）｜Lv.75｜5%<br>华蓝洞窟 地下2楼｜草地（全天）｜Lv.45｜10%<br>岩山隧道 1楼｜草地（全天）｜Lv.53｜5%<br>擂钵山（瀑布上方房间）｜草地（夜晚）｜Lv.39｜20%<br>擂钵山（瀑布上方房间）｜草地（早晨/白天）｜Lv.39｜30%<br>断崖洞窟｜草地（全天）｜Lv.34｜4%<br>进化｜由腕力升级（等级 28）</td>
        </tr>
        <tr>
            <td>68</td>
            <td><img src="https://www.serebii.net/pokemon/art/068.png"></td>
            <td>怪力</td>
            <td>45号道路｜草地（白天）｜Lv.42｜5%<br>进化｜由豪力升级并学会招式（十字劈）</td>
        </tr>
        <tr>
            <td>69</td>
            <td><img src="https://www.serebii.net/pokemon/art/069.png"></td>
            <td>喇叭芽</td>
            <td>24号道路｜草地大量出现｜Lv.50<br>24号道路｜草地（早晨）｜Lv.50｜60%<br>24号道路｜草地（白天/夜晚）｜Lv.55｜5%<br>24号道路｜草地（白天）｜Lv.50｜20%<br>25号道路｜草地（夜晚）｜Lv.55｜4%<br>25号道路｜草地（早晨）｜Lv.50｜30%<br>25号道路｜草地（白天）｜Lv.50｜20%<br>31号道路｜草地（全天）｜Lv.3｜10%<br>32号道路｜草地大量出现｜Lv.6<br>32号道路｜草地（夜晚）｜Lv.6｜10%<br>32号道路｜草地（早晨）｜Lv.6｜20%<br>32号道路｜草地（白天）｜Lv.6｜30%<br>44号道路｜草地（夜晚）｜Lv.35｜10%<br>44号道路｜草地（早晨）｜Lv.35｜20%<br>5号道路｜草地（全天）｜Lv.50｜10%<br>5号道路｜草地（早晨/白天）｜Lv.48｜20%<br>6号道路｜草地（夜晚）｜Lv.44｜10%<br>6号道路｜草地（早晨/白天）｜Lv.43｜30%</td>
        </tr>
        <tr>
            <td>70</td>
            <td><img src="https://www.serebii.net/pokemon/art/070.png"></td>
            <td>口呆花</td>
            <td>24号道路｜草地（夜晚）｜Lv.55｜5%<br>24号道路｜草地（早晨）｜Lv.55｜15%<br>24号道路｜草地（白天）｜Lv.55｜9%<br>25号道路｜草地（全天）｜Lv.55｜5%<br>44号道路｜草地（早晨/白天）｜Lv.40｜5%<br>44号道路｜草地（早晨）｜Lv.34｜20%<br>44号道路｜草地（早晨）｜Lv.35｜10%<br>进化｜由喇叭芽升级（等级 21）</td>
        </tr>
        <tr>
            <td>71</td>
            <td><img src="https://www.serebii.net/pokemon/art/071.png"></td>
            <td>大食花</td>
            <td>44号道路｜草地（夜晚）｜Lv.40｜5%<br>进化｜由口呆花使用道具（叶之石）</td>
        </tr>
        <tr>
            <td>72</td>
            <td><img src="https://www.serebii.net/pokemon/art/072.png"></td>
            <td>玛瑙水母</td>
            <td>12号道路｜冲浪大量出现｜Lv.45–60<br>12号道路｜冲浪｜Lv.45–60｜60%<br>12号道路｜厉害钓竿｜Lv.40｜80%<br>12号道路｜好钓竿大量出现｜Lv.20<br>12号道路｜好钓竿｜Lv.20｜60%<br>12号道路｜旧钓竿｜Lv.10｜5%<br>13号道路｜冲浪大量出现｜Lv.25<br>13号道路｜冲浪｜Lv.25｜60%<br>13号道路｜厉害钓竿｜Lv.40｜80%<br>13号道路｜好钓竿大量出现｜Lv.40<br>13号道路｜旧钓竿｜Lv.10｜5%<br>19号道路｜冲浪｜Lv.45–55｜60%<br>20号道路｜冲浪大量出现｜Lv.50–60<br>20号道路｜冲浪｜Lv.50–60｜60%<br>20号道路｜好钓竿｜Lv.20｜40%<br>20号道路｜旧钓竿｜Lv.10｜5%<br>21号道路｜冲浪大量出现｜Lv.35–50<br>21号道路｜冲浪｜Lv.35–50｜60%<br>21号道路｜好钓竿｜Lv.20｜40%<br>21号道路｜旧钓竿｜Lv.10｜5%<br>26号道路｜冲浪大量出现｜Lv.30–40<br>26号道路｜冲浪｜Lv.30–40｜60%<br>26号道路｜好钓竿｜Lv.20｜40%<br>26号道路｜旧钓竿｜Lv.10｜5%<br>27号道路｜冲浪｜Lv.20–50｜60%<br>27号道路｜好钓竿｜Lv.20｜40%<br>27号道路｜旧钓竿｜Lv.10｜5%<br>32号道路｜冲浪大量出现｜Lv.10–40<br>32号道路｜冲浪｜Lv.10–40｜60%<br>32号道路｜厉害钓竿｜Lv.40｜80%<br>32号道路｜好钓竿大量出现｜Lv.20<br>32号道路｜好钓竿｜Lv.20｜59%<br>34号道路｜冲浪大量出现｜Lv.15–40<br>34号道路｜冲浪｜Lv.15–40｜60%<br>40号道路｜冲浪大量出现｜Lv.20–40<br>40号道路｜冲浪｜Lv.20–40｜60%<br>41号道路｜冲浪大量出现｜Lv.30–35<br>41号道路｜冲浪｜Lv.30–35｜60%<br>41号道路｜好钓竿｜Lv.20｜40%<br>41号道路｜旧钓竿｜Lv.10｜5%<br>44号道路｜冲浪｜Lv.20–40｜5%<br>47号道路｜冲浪大量出现｜Lv.15–40<br>47号道路｜冲浪｜Lv.15–40｜60%<br>47号道路｜好钓竿｜Lv.20｜40%<br>47号道路｜旧钓竿｜Lv.10｜5%<br>吉花市｜冲浪大量出现｜Lv.15–40<br>吉花市｜冲浪｜Lv.15–40｜60%<br>枯叶市｜冲浪｜Lv.40–50｜90%<br>枯叶市｜好钓竿｜Lv.20｜40%<br>枯叶市｜旧钓竿｜Lv.10｜5%<br>浅葱市｜冲浪大量出现｜Lv.15–40<br>浅葱市｜冲浪｜Lv.10–40｜30%<br>浅葱市｜冲浪｜Lv.15–40｜60%<br>湛蓝市｜冲浪大量出现｜Lv.15–40<br>湛蓝市｜冲浪｜Lv.15–40｜60%<br>漩涡岛 1楼｜冲浪大量出现｜Lv.15–30<br>漩涡岛 1楼｜冲浪｜Lv.15–30｜60%<br>真新镇｜冲浪大量出现｜Lv.45–55<br>真新镇｜冲浪｜Lv.45–55｜60%<br>真新镇｜好钓竿｜Lv.20｜40%<br>真新镇｜旧钓竿｜Lv.10｜5%<br>红莲岛｜冲浪大量出现｜Lv.40–55<br>红莲岛｜冲浪｜Lv.40–55｜60%<br>红莲岛｜好钓竿｜Lv.20｜40%<br>红莲岛｜旧钓竿｜Lv.10｜5%<br>若叶镇｜冲浪大量出现｜Lv.15–40<br>若叶镇｜冲浪｜Lv.15–40｜60%<br>连接洞窟 地下2楼｜冲浪大量出现｜Lv.10–40<br>连接洞窟 地下2楼｜冲浪｜Lv.10–40｜60%</td>
        </tr>
        <tr>
            <td>73</td>
            <td><img src="https://www.serebii.net/pokemon/art/073.png"></td>
            <td>毒刺水母</td>
            <td>12号道路｜冲浪｜Lv.45–60｜5%<br>13号道路｜冲浪｜Lv.25｜5%<br>19号道路｜冲浪｜Lv.45–55｜5%<br>20号道路｜冲浪｜Lv.50–60｜9%<br>20号道路｜厉害钓竿｜Lv.40｜16%<br>21号道路｜冲浪｜Lv.35–50｜5%<br>21号道路｜厉害钓竿｜Lv.40｜16%<br>26号道路｜冲浪｜Lv.30–40｜5%<br>26号道路｜厉害钓竿｜Lv.40｜16%<br>27号道路｜冲浪｜Lv.20–50｜5%<br>27号道路｜厉害钓竿｜Lv.40｜16%<br>32号道路｜冲浪｜Lv.15–40｜4%<br>34号道路｜冲浪｜Lv.15–40｜4%<br>40号道路｜冲浪｜Lv.20–40｜5%<br>41号道路｜冲浪｜Lv.30–35｜30%<br>41号道路｜厉害钓竿｜Lv.40｜16%<br>47号道路｜厉害钓竿｜Lv.40｜16%<br>吉花市｜冲浪｜Lv.15–40｜4%<br>枯叶市｜冲浪｜Lv.40–50｜5%<br>枯叶市｜厉害钓竿｜Lv.40｜16%<br>浅葱市｜冲浪｜Lv.15–40｜5%<br>湛蓝市｜冲浪｜Lv.15–40｜5%<br>漩涡岛 1楼｜冲浪｜Lv.15–30｜5%<br>真新镇｜冲浪｜Lv.45–55｜9%<br>真新镇｜厉害钓竿｜Lv.40｜16%<br>红莲岛｜冲浪｜Lv.40–55｜5%<br>红莲岛｜厉害钓竿｜Lv.40｜16%<br>若叶镇｜冲浪｜Lv.15–40｜9%<br>若叶镇｜厉害钓竿｜Lv.40｜16%<br>连接洞窟 地下2楼｜冲浪｜Lv.15–40｜4%<br>进化｜由玛瑙水母升级（等级 30）</td>
        </tr>
        <tr>
            <td>74</td>
            <td><img src="https://www.serebii.net/pokemon/art/074.png"></td>
            <td>小拳石</td>
            <td>45号道路｜草地（早晨）｜Lv.37｜30%<br>45号道路｜草地（白天）｜Lv.37｜20%<br>46号道路｜草地大量出现｜Lv.4<br>46号道路｜草地（夜晚）｜Lv.5｜9%<br>46号道路｜草地（早晨）｜Lv.4｜30%<br>46号道路｜草地（早晨）｜Lv.5｜10%<br>46号道路｜草地（白天/夜晚）｜Lv.4｜20%<br>46号道路｜草地（白天）｜Lv.5｜5%<br>华蓝洞窟 1楼｜碎岩｜Lv.22–24｜90%<br>地鼠洞穴｜草地（早晨）｜Lv.50｜10%<br>岩山隧道 1楼｜草地（全天）｜Lv.47｜20%<br>岩山隧道 1楼｜草地（全天）｜Lv.50｜10%<br>岩山隧道 地下1楼｜草地（全天）｜Lv.48｜20%<br>岩山隧道 地下1楼｜草地（全天）｜Lv.50｜10%<br>擂钵山 地下1楼｜草地（全天）｜Lv.22｜5%<br>擂钵山（中央房间）｜草地大量出现｜Lv.20<br>擂钵山（中央房间）｜草地（早晨/夜晚）｜Lv.20｜50%<br>擂钵山（中央房间）｜草地（白天）｜Lv.20｜40%<br>擂钵山（瀑布上方房间）｜草地（早晨）｜Lv.39｜20%<br>擂钵山（瀑布上方房间）｜草地（白天/夜晚）｜Lv.39｜10%<br>擂钵山（瀑布房间）｜草地（全天）｜Lv.25｜5%<br>断崖洞窟｜草地（全天）｜Lv.32｜20%<br>月见山 1楼｜草地（全天）｜Lv.50｜30%<br>月见山 2楼｜草地（全天）｜Lv.50｜30%<br>连接洞窟 1楼｜草地大量出现｜Lv.8<br>连接洞窟 1楼｜草地（全天）｜Lv.8｜30%<br>连接洞窟 地下1楼｜草地大量出现｜Lv.9<br>连接洞窟 地下1楼｜草地（早晨/夜晚）｜Lv.9｜30%<br>连接洞窟 地下1楼｜草地（白天）｜Lv.9｜20%<br>连接洞窟 地下2楼｜草地（全天）｜Lv.30｜10%<br>阿露福遗迹（外部）｜碎岩｜Lv.3–6｜10%<br>阿露福遗迹（外部）｜碎岩｜Lv.8–14｜90%<br>黑暗洞穴（31号道路入口）｜碎岩｜Lv.8–14｜10%<br>黑暗洞穴（31号道路入口）｜草地（夜晚）｜Lv.4｜20%<br>黑暗洞穴（31号道路入口）｜草地（早晨/白天）｜Lv.5｜10%<br>黑暗洞穴（31号道路入口）｜草地（早晨）｜Lv.4｜50%<br>黑暗洞穴（45号道路入口）｜草地大量出现｜Lv.43<br>黑暗洞穴（45号道路入口）｜草地（早晨）｜Lv.43｜30%<br>黑暗洞穴（45号道路入口）｜草地（白天/夜晚）｜Lv.43｜20%</td>
        </tr>
        <tr>
            <td>75</td>
            <td><img src="https://www.serebii.net/pokemon/art/075.png"></td>
            <td>隆隆石</td>
            <td>45号道路｜草地（早晨/夜晚）｜Lv.37｜20%<br>45号道路｜草地（早晨/夜晚）｜Lv.42｜5%<br>45号道路｜草地（早晨/白天）｜Lv.40｜10%<br>冠军之路 1楼｜草地大量出现｜Lv.44<br>冠军之路 1楼｜草地（全天）｜Lv.44｜30%<br>冠军之路 2楼｜草地大量出现｜Lv.45<br>冠军之路 2楼｜草地（全天）｜Lv.45｜30%<br>冠军之路 3楼｜草地大量出现｜Lv.45<br>冠军之路 3楼｜草地（夜晚）｜Lv.45｜20%<br>冠军之路 3楼｜草地（早晨/白天）｜Lv.45｜30%<br>华蓝洞窟 1楼｜碎岩｜Lv.26–30｜10%<br>地鼠洞穴｜草地（夜晚）｜Lv.50｜10%<br>擂钵山（瀑布上方房间）｜草地大量出现｜Lv.39<br>擂钵山（瀑布上方房间）｜草地（全天）｜Lv.39｜20%<br>断崖洞窟｜草地（早晨/白天）｜Lv.34｜4%<br>白银山 1楼｜草地（夜晚）｜Lv.70｜5%<br>白银山 1楼｜草地（早晨/白天）｜Lv.70｜10%<br>白银山 1楼｜草地（早晨）｜Lv.65｜10%<br>黑暗洞穴（45号道路入口）｜草地（全天）｜Lv.45｜10%<br>进化｜由小拳石升级（等级 25）</td>
        </tr>
        <tr>
            <td>76</td>
            <td><img src="https://www.serebii.net/pokemon/art/076.png"></td>
            <td>隆隆岩</td>
            <td>冠军之路 3楼｜草地（夜晚）｜Lv.50｜5%<br>进化｜由隆隆石升级并学会招式（地震）</td>
        </tr>
        <tr>
            <td>77</td>
            <td><img src="https://www.serebii.net/pokemon/art/077.png"></td>
            <td>小火马</td>
            <td>22号道路｜草地（全天）｜Lv.56｜5%<br>26号道路｜草地（夜晚）｜Lv.42｜10%<br>26号道路｜草地（早晨/白天）｜Lv.42｜20%<br>27号道路｜草地（全天）｜Lv.45｜5%<br>28号道路｜草地（全天）｜Lv.60｜30%<br>白银山（外部·宝可梦中心附近）｜草地（全天）｜Lv.64｜20%<br>白银山（外部·宝可梦中心附近）｜草地（全天）｜Lv.65｜10%</td>
        </tr>
        <tr>
            <td>78</td>
            <td><img src="https://www.serebii.net/pokemon/art/078.png"></td>
            <td>烈焰马</td>
            <td>21号道路｜草地（夜晚）｜Lv.60｜1%<br>28号道路｜草地（夜晚）｜Lv.66｜9%<br>28号道路｜草地（早晨/白天）｜Lv.66｜10%<br>白银山（外部·宝可梦中心附近）｜草地（夜晚）｜Lv.66｜5%<br>白银山（外部·宝可梦中心附近）｜草地（早晨/白天）｜Lv.66｜10%<br>进化｜由小火马升级（等级 40）</td>
        </tr>
        <tr>
            <td>79</td>
            <td><img src="https://www.serebii.net/pokemon/art/079.png"></td>
            <td>呆呆兽</td>
            <td>22号道路｜草地（白天）｜Lv.55｜10%<br>呆呆兽之井 1楼｜冲浪大量出现｜Lv.10–40<br>呆呆兽之井 1楼｜冲浪｜Lv.10–40｜60%<br>呆呆兽之井 1楼｜草地（全天）｜Lv.9｜15%<br>呆呆兽之井 地下2楼｜冲浪大量出现｜Lv.10–40<br>呆呆兽之井 地下2楼｜冲浪｜Lv.10–40｜60%<br>呆呆兽之井 地下2楼｜草地（全天）｜Lv.30｜14%<br>都城瀑布｜冲浪｜Lv.20–45｜30%<br>都城瀑布｜草地（全天）｜Lv.45｜15%</td>
        </tr>
        <tr>
            <td>80</td>
            <td><img src="https://www.serebii.net/pokemon/art/080.png"></td>
            <td>呆壳兽</td>
            <td>14号道路｜草地（夜晚）｜Lv.56｜1%<br>双子岛 地下4楼｜冲浪｜Lv.35–48｜1%<br>双子岛 地下4楼｜冲浪｜Lv.50｜4%<br>呆呆兽之井 地下2楼｜冲浪｜Lv.15–40｜9%<br>进化｜由呆呆兽升级（等级 37）</td>
        </tr>
        <tr>
            <td>81</td>
            <td><img src="https://www.serebii.net/pokemon/art/081.png"></td>
            <td>小磁怪*</td>
            <td>11号道路｜草地（全天）｜Lv.46｜10%<br>11号道路｜草地（全天）｜Lv.51｜5%<br>22号道路｜草地（夜晚）｜Lv.55｜10%<br>38号道路｜草地（全天）｜Lv.18｜20%<br>39号道路｜草地（夜晚）｜Lv.19｜10%<br>39号道路｜草地（早晨/白天）｜Lv.19｜20%<br>6号道路｜草地（全天）｜Lv.49｜10%</td>
        </tr>
        <tr>
            <td>82</td>
            <td><img src="https://www.serebii.net/pokemon/art/082.png"></td>
            <td>三合一磁怪*</td>
            <td>15号道路｜草地（夜晚）｜Lv.54｜1%<br>华蓝洞窟 1楼｜草地（全天）｜Lv.60｜10%<br>华蓝洞窟 1楼｜草地（早晨/白天）｜Lv.65｜1%<br>华蓝洞窟 地下1楼｜草地（全天）｜Lv.60｜10%<br>华蓝洞窟 地下2楼｜草地（全天）｜Lv.45｜10%<br>华蓝洞窟 地下2楼｜草地（全天）｜Lv.47｜5%<br>进化｜由小磁怪*升级（等级 30）</td>
        </tr>
        <tr>
            <td>83</td>
            <td><img src="https://www.serebii.net/pokemon/art/083.png"></td>
            <td>大葱鸭</td>
            <td>22号道路｜草地（夜晚）｜Lv.53｜10%<br>38号道路｜草地（全天）｜Lv.18｜10%<br>38号道路｜草地（全天）｜Lv.20｜5%<br>39号道路｜草地（全天）｜Lv.19｜10%<br>39号道路｜草地（全天）｜Lv.20｜5%<br>47号道路｜草地（早晨/白天）｜Lv.41｜20%<br>48号道路｜草地（早晨/白天）｜Lv.25｜20%</td>
        </tr>
        <tr>
            <td>84</td>
            <td><img src="https://www.serebii.net/pokemon/art/084.png"></td>
            <td>嘟嘟</td>
            <td>22号道路｜草地（夜晚）｜Lv.53｜10%<br>22号道路｜草地（早晨/白天）｜Lv.54｜10%<br>26号道路｜草地大量出现｜Lv.42<br>26号道路｜草地（早晨/白天）｜Lv.45｜10%<br>26号道路｜草地（早晨）｜Lv.42｜30%<br>27号道路｜草地大量出现｜Lv.42<br>27号道路｜草地（早晨）｜Lv.42｜50%<br>27号道路｜草地（白天）｜Lv.42｜20%<br>28号道路｜草地（早晨/白天）｜Lv.66｜5%<br>白银山（外部·宝可梦中心附近）｜草地（早晨/白天）｜Lv.66｜4%<br>白银山（外部·宝可梦中心附近）｜草地（早晨/白天）｜Lv.69｜1%</td>
        </tr>
        <tr>
            <td>85</td>
            <td><img src="https://www.serebii.net/pokemon/art/085.png"></td>
            <td>嘟嘟利</td>
            <td>17号道路｜草地（夜晚）｜Lv.55｜4%<br>26号道路｜草地（早晨/白天）｜Lv.45｜5%<br>28号道路｜草地（早晨）｜Lv.66｜4%<br>28号道路｜草地（白天）｜Lv.66｜5%<br>白银山（外部·宝可梦中心附近）｜草地（早晨/白天）｜Lv.69｜4%<br>进化｜由嘟嘟升级（等级 31）</td>
        </tr>
        <tr>
            <td>86</td>
            <td><img src="https://www.serebii.net/pokemon/art/086.png"></td>
            <td>小海狮</td>
            <td>21号道路｜草地（早晨）｜Lv.55｜20%<br>47号道路｜冲浪｜Lv.10–40｜30%<br>双子岛 地下1楼｜草地大量出现｜Lv.57<br>双子岛 地下1楼｜草地（全天）｜Lv.57｜20%<br>双子岛 地下1楼｜草地（全天）｜Lv.60｜10%<br>双子岛 地下2楼｜草地大量出现｜Lv.57<br>双子岛 地下2楼｜草地（全天）｜Lv.57｜20%<br>双子岛 地下2楼｜草地（全天）｜Lv.60｜10%<br>双子岛 地下3楼｜草地（全天）｜Lv.60｜10%<br>双子岛 地下4楼｜冲浪大量出现｜Lv.30–40<br>双子岛 地下4楼｜冲浪｜Lv.30–40｜60%<br>双子岛 地下4楼｜草地大量出现｜Lv.60<br>双子岛 地下4楼｜草地（全天）｜Lv.60｜10%<br>漩涡岛 1楼｜草地（全天）｜Lv.45｜14%<br>漩涡岛 地下1楼｜草地（全天）｜Lv.45｜14%<br>漩涡岛 地下2楼｜草地（全天）｜Lv.42｜10%<br>漩涡岛 地下2楼｜草地（全天）｜Lv.45｜4%<br>漩涡岛 地下3楼（俯瞰洛奇亚房间的岩架）｜草地（全天）｜Lv.42｜10%<br>漩涡岛 地下3楼（俯瞰洛奇亚房间的岩架）｜草地（全天）｜Lv.45｜5%</td>
        </tr>
        <tr>
            <td>87</td>
            <td><img src="https://www.serebii.net/pokemon/art/087.png"></td>
            <td>白海狮</td>
            <td>21号道路｜草地（早晨）｜Lv.60｜6%<br>双子岛 地下3楼｜草地大量出现｜Lv.58<br>双子岛 地下3楼｜草地（全天）｜Lv.58｜20%<br>双子岛 地下3楼｜草地（全天）｜Lv.62｜4%<br>双子岛 地下4楼｜草地（全天）｜Lv.60｜20%<br>双子岛 地下4楼｜草地（全天）｜Lv.65｜4%<br>进化｜由小海狮升级（等级 34）</td>
        </tr>
        <tr>
            <td>88</td>
            <td><img src="https://www.serebii.net/pokemon/art/088.png"></td>
            <td>臭泥</td>
            <td>16号道路｜草地大量出现｜Lv.48<br>16号道路｜草地（夜晚）｜Lv.47｜30%<br>16号道路｜草地（早晨）｜Lv.46｜10%<br>16号道路｜草地（早晨）｜Lv.48｜40%<br>16号道路｜草地（白天）｜Lv.48｜30%<br>17号道路｜草地（早晨/夜晚）｜Lv.50｜40%<br>17号道路｜草地（白天）｜Lv.50｜10%<br>18号道路｜草地大量出现｜Lv.50<br>18号道路｜草地（夜晚）｜Lv.50｜20%<br>18号道路｜草地（早晨/白天）｜Lv.50｜30%<br>21号道路｜草地（早晨）｜Lv.55｜10%<br>玉虹市｜冲浪大量出现｜Lv.30–40<br>玉虹市｜冲浪｜Lv.30–40｜60%</td>
        </tr>
        <tr>
            <td>89</td>
            <td><img src="https://www.serebii.net/pokemon/art/089.png"></td>
            <td>臭臭泥</td>
            <td>16号道路｜草地（全天）｜Lv.52｜5%<br>17号道路｜草地（全天）｜Lv.55｜5%<br>18号道路｜草地（夜晚）｜Lv.55｜9%<br>18号道路｜草地（早晨/白天）｜Lv.55｜4%<br>21号道路｜草地（白天）｜Lv.60｜5%<br>玉虹市｜冲浪｜Lv.30–40｜5%<br>进化｜由臭泥升级（等级 38）</td>
        </tr>
        <tr>
            <td>90</td>
            <td><img src="https://www.serebii.net/pokemon/art/090.png"></td>
            <td>大舌贝</td>
            <td>20号道路｜厉害钓竿｜Lv.40｜40%<br>20号道路｜好钓竿大量出现｜Lv.20<br>20号道路｜好钓竿｜Lv.20｜4%<br>21号道路｜厉害钓竿｜Lv.40｜40%<br>21号道路｜好钓竿大量出现｜Lv.20<br>21号道路｜好钓竿｜Lv.20｜4%<br>22号道路｜冲浪｜Lv.10–50｜5%<br>26号道路｜厉害钓竿｜Lv.40｜40%<br>26号道路｜好钓竿大量出现｜Lv.20<br>26号道路｜好钓竿｜Lv.20｜4%<br>27号道路｜厉害钓竿｜Lv.40｜40%<br>27号道路｜好钓竿大量出现｜Lv.20<br>27号道路｜好钓竿｜Lv.20｜4%<br>41号道路｜厉害钓竿｜Lv.40｜40%<br>41号道路｜好钓竿大量出现｜Lv.20<br>41号道路｜好钓竿｜Lv.20｜4%<br>47号道路｜厉害钓竿｜Lv.40｜40%<br>47号道路｜好钓竿大量出现｜Lv.20<br>47号道路｜好钓竿｜Lv.20｜4%<br>枯叶市｜厉害钓竿｜Lv.40｜40%<br>枯叶市｜好钓竿大量出现｜Lv.20<br>枯叶市｜好钓竿｜Lv.20｜4%<br>真新镇｜厉害钓竿｜Lv.40｜40%<br>真新镇｜好钓竿大量出现｜Lv.20<br>真新镇｜好钓竿｜Lv.20｜4%<br>红莲岛｜厉害钓竿｜Lv.40｜40%<br>红莲岛｜好钓竿大量出现｜Lv.20<br>红莲岛｜好钓竿｜Lv.20｜4%<br>若叶镇｜厉害钓竿｜Lv.40｜40%<br>若叶镇｜好钓竿大量出现｜Lv.40</td>
        </tr>
        <tr>
            <td>91</td>
            <td><img src="https://www.serebii.net/pokemon/art/091.png"></td>
            <td>刺甲贝</td>
            <td>都城瀑布｜冲浪｜Lv.20–45｜5%<br>进化｜由大舌贝使用道具（水之石）</td>
        </tr>
        <tr>
            <td>92</td>
            <td><img src="https://www.serebii.net/pokemon/art/092.png"></td>
            <td>鬼斯</td>
            <td>喇叭芽之塔 2楼｜草地（夜晚）｜Lv.3｜30%<br>喇叭芽之塔 2楼｜草地（夜晚）｜Lv.6｜5%<br>喇叭芽之塔 3楼｜草地（夜晚）｜Lv.3｜30%<br>喇叭芽之塔 3楼｜草地（夜晚）｜Lv.8｜5%<br>铃铛塔 10楼｜草地（夜晚）｜Lv.44｜60%<br>铃铛塔 2楼｜草地（夜晚）｜Lv.40｜30%<br>铃铛塔 3楼｜草地（夜晚）｜Lv.40｜30%<br>铃铛塔 4楼｜草地（夜晚）｜Lv.40｜40%<br>铃铛塔 5楼｜草地（夜晚）｜Lv.40｜30%<br>铃铛塔 6楼｜草地（夜晚）｜Lv.40｜30%<br>铃铛塔 7楼｜草地（夜晚）｜Lv.40｜30%<br>铃铛塔 8楼｜草地（夜晚）｜Lv.40｜10%<br>铃铛塔 8楼｜草地（夜晚）｜Lv.41｜30%<br>铃铛塔 9楼｜草地（夜晚）｜Lv.42｜70%</td>
        </tr>
        <tr>
            <td>93</td>
            <td><img src="https://www.serebii.net/pokemon/art/093.png"></td>
            <td>鬼斯通</td>
            <td>8号道路｜草地（夜晚）｜Lv.49｜30%<br>铃铛塔 10楼｜草地（夜晚）｜Lv.47｜5%<br>铃铛塔 2楼｜草地（夜晚）｜Lv.40｜20%<br>进化｜由鬼斯升级（等级 25）</td>
        </tr>
        <tr>
            <td>94</td>
            <td><img src="https://www.serebii.net/pokemon/art/094.png"></td>
            <td>耿鬼</td>
            <td>13号道路｜草地（夜晚）｜Lv.52｜1%<br>铃铛塔 2楼｜草地（夜晚）｜Lv.40｜5%<br>进化｜由鬼斯通夜晚亲密度</td>
        </tr>
        <tr>
            <td>95</td>
            <td><img src="https://www.serebii.net/pokemon/art/095.png"></td>
            <td>大岩蛇</td>
            <td>冠军之路 1楼｜草地（早晨）｜Lv.47｜4%<br>冠军之路 1楼｜草地（白天/夜晚）｜Lv.47｜5%<br>冠军之路 2楼｜草地（夜晚）｜Lv.50｜5%<br>冠军之路 2楼｜草地（早晨/白天）｜Lv.50｜6%<br>冠军之路 3楼｜草地（夜晚）｜Lv.50｜10%<br>冠军之路 3楼｜草地（早晨/白天）｜Lv.50｜15%<br>地鼠洞穴｜草地（夜晚）｜Lv.50｜20%<br>岩山隧道 地下1楼｜草地（早晨）｜Lv.50｜20%<br>岩山隧道 地下1楼｜草地（白天/夜晚）｜Lv.50｜10%<br>断崖洞窟｜草地（早晨/夜晚）｜Lv.33｜10%<br>白银山 1楼｜草地大量出现｜Lv.65<br>白银山 1楼｜草地（夜晚）｜Lv.65｜20%<br>白银山 1楼｜草地（早晨/白天）｜Lv.65｜30%<br>白银山（山腰）｜草地（早晨）｜Lv.68｜30%<br>白银山（山腰）｜草地（白天）｜Lv.68｜10%<br>连接洞窟 1楼｜草地（全天）｜Lv.11｜5%<br>连接洞窟 地下1楼｜草地（夜晚）｜Lv.11｜5%<br>连接洞窟 地下1楼｜草地（早晨/白天）｜Lv.11｜10%<br>连接洞窟 地下2楼｜草地（全天）｜Lv.30｜5%</td>
        </tr>
        <tr>
            <td>96</td>
            <td><img src="https://www.serebii.net/pokemon/art/096.png"></td>
            <td>催眠貘</td>
            <td>11号道路｜草地大量出现｜Lv.46<br>11号道路｜草地（早晨/夜晚）｜Lv.51｜5%<br>11号道路｜草地（早晨）｜Lv.46｜30%<br>11号道路｜草地（白天/夜晚）｜Lv.46｜20%<br>18号道路｜草地（白天）｜Lv.50｜10%<br>34号道路｜草地（夜晚）｜Lv.10｜20%<br>34号道路｜草地（早晨）｜Lv.10｜30%<br>34号道路｜草地（早晨）｜Lv.12｜10%<br>35号道路｜草地（夜晚）｜Lv.15｜10%<br>35号道路｜草地（早晨/白天）｜Lv.15｜20%</td>
        </tr>
        <tr>
            <td>97</td>
            <td><img src="https://www.serebii.net/pokemon/art/097.png"></td>
            <td>引梦貘人</td>
            <td>11号道路｜草地（早晨）｜Lv.51｜10%<br>11号道路｜草地（白天/夜晚）｜Lv.51｜9%<br>18号道路｜草地（夜晚）｜Lv.50｜10%<br>进化｜由催眠貘升级（等级 26）</td>
        </tr>
        <tr>
            <td>98</td>
            <td><img src="https://www.serebii.net/pokemon/art/098.png"></td>
            <td>大钳蟹</td>
            <td>13号道路｜冲浪｜Lv.25｜5%<br>19号道路｜厉害钓竿｜Lv.40｜56%<br>19号道路｜好钓竿｜Lv.20｜56%<br>19号道路｜旧钓竿｜Lv.10｜5%<br>19号道路｜碎岩｜Lv.24–27｜10%<br>34号道路｜厉害钓竿｜Lv.40｜56%<br>34号道路｜好钓竿｜Lv.20｜56%<br>34号道路｜旧钓竿｜Lv.10｜5%<br>40号道路｜厉害钓竿｜Lv.40｜56%<br>40号道路｜好钓竿｜Lv.20｜56%<br>40号道路｜旧钓竿｜Lv.10｜5%<br>双子岛 地下4楼｜好钓竿｜Lv.20｜16%<br>双子岛 地下4楼｜旧钓竿｜Lv.10｜5%<br>吉花市｜厉害钓竿｜Lv.40｜56%<br>断崖洞窟｜碎岩｜Lv.20–26｜90%<br>断崖洞窟｜草地（全天）｜Lv.32｜10%<br>浅葱市｜厉害钓竿｜Lv.40｜41%<br>浅葱市｜好钓竿｜Lv.20｜41%<br>浅葱市｜旧钓竿｜Lv.10｜5%<br>湛蓝市｜厉害钓竿｜Lv.40｜56%<br>湛蓝市｜好钓竿｜Lv.20｜56%<br>湛蓝市｜旧钓竿｜Lv.10｜5%<br>湛蓝市｜碎岩｜Lv.15–24｜90%<br>漩涡岛 1楼｜厉害钓竿｜Lv.40｜40%<br>漩涡岛 1楼｜好钓竿｜Lv.20｜56%<br>漩涡岛 1楼｜旧钓竿｜Lv.10｜5%<br>漩涡岛 1楼｜草地大量出现｜Lv.40<br>漩涡岛 1楼｜草地（早晨）｜Lv.40｜50%<br>漩涡岛 1楼｜草地（白天/夜晚）｜Lv.40｜30%<br>漩涡岛 地下1楼｜草地大量出现｜Lv.42<br>漩涡岛 地下1楼｜草地（全天）｜Lv.42｜30%<br>漩涡岛 地下1楼｜草地（夜晚）｜Lv.44｜10%<br>漩涡岛 地下1楼｜草地（早晨）｜Lv.44｜20%<br>漩涡岛 地下2楼｜厉害钓竿｜Lv.40｜40%<br>漩涡岛 地下2楼｜好钓竿｜Lv.20｜56%<br>漩涡岛 地下2楼｜旧钓竿｜Lv.10｜5%<br>漩涡岛 地下2楼｜草地大量出现｜Lv.43<br>漩涡岛 地下2楼｜草地（全天）｜Lv.42｜10%<br>漩涡岛 地下2楼｜草地（全天）｜Lv.43｜20%<br>漩涡岛 地下2楼｜草地（全天）｜Lv.44｜20%<br>漩涡岛 地下3楼（俯瞰洛奇亚房间的岩架）｜草地大量出现｜Lv.42<br>漩涡岛 地下3楼（俯瞰洛奇亚房间的岩架）｜草地（全天）｜Lv.42｜30%<br>漩涡岛 地下3楼（俯瞰洛奇亚房间的岩架）｜草地（夜晚）｜Lv.45｜10%<br>漩涡岛 地下3楼（俯瞰洛奇亚房间的岩架）｜草地（早晨/白天）｜Lv.45｜20%<br>连接洞窟 地下2楼｜厉害钓竿｜Lv.40｜41%<br>连接洞窟 地下2楼｜好钓竿｜Lv.20｜41%<br>连接洞窟 地下2楼｜旧钓竿｜Lv.10｜5%</td>
        </tr>
        <tr>
            <td>99</td>
            <td><img src="https://www.serebii.net/pokemon/art/099.png"></td>
            <td>巨钳蟹</td>
            <td>10号道路｜冲浪｜Lv.15–50｜5%<br>19号道路｜厉害钓竿｜Lv.40｜4%<br>19号道路｜碎岩｜Lv.28–31｜90%<br>34号道路｜厉害钓竿｜Lv.40｜4%<br>40号道路｜厉害钓竿｜Lv.40｜4%<br>双子岛 地下4楼｜厉害钓竿｜Lv.40｜15%<br>吉花市｜厉害钓竿｜Lv.40｜4%<br>断崖洞窟｜碎岩｜Lv.28–31｜10%<br>断崖洞窟｜草地（全天）｜Lv.33｜10%<br>浅葱市｜厉害钓竿｜Lv.40｜4%<br>湛蓝市｜厉害钓竿｜Lv.40｜4%<br>漩涡岛 1楼｜厉害钓竿｜Lv.40｜16%<br>漩涡岛 地下2楼｜厉害钓竿｜Lv.40｜16%<br>连接洞窟 地下2楼｜厉害钓竿｜Lv.40｜4%<br>进化｜由大钳蟹升级（等级 28）</td>
        </tr>
        <tr>
            <td>100</td>
            <td><img src="https://www.serebii.net/pokemon/art/100.png"></td>
            <td>霹雳电球</td>
            <td>10号道路｜草地（全天）｜Lv.47｜30%</td>
        </tr>
        <tr>
            <td>101</td>
            <td><img src="https://www.serebii.net/pokemon/art/101.png"></td>
            <td>顽皮雷弹</td>
            <td>15号道路｜草地（夜晚）｜Lv.54｜4%<br>华蓝洞窟 1楼｜草地（全天）｜Lv.60｜5%<br>华蓝洞窟 地下1楼｜草地（全天）｜Lv.65｜5%<br>华蓝洞窟 地下2楼｜草地（全天）｜Lv.46｜5%<br>进化｜由霹雳电球升级（等级 30）</td>
        </tr>
        <tr>
            <td>102</td>
            <td><img src="https://www.serebii.net/pokemon/art/102.png"></td>
            <td>蛋蛋</td>
            <td>16号道路｜草地（夜晚）｜Lv.46｜10%</td>
        </tr>
        <tr>
            <td>103</td>
            <td><img src="https://www.serebii.net/pokemon/art/103.png"></td>
            <td>椰蛋树</td>
            <td>18号道路｜草地（夜晚）｜Lv.50｜20%<br>进化｜由蛋蛋使用道具（叶之石）</td>
        </tr>
        <tr>
            <td>104</td>
            <td><img src="https://www.serebii.net/pokemon/art/104.png"></td>
            <td>卡拉卡拉</td>
            <td>22号道路｜草地（夜晚）｜Lv.54｜5%<br>岩山隧道 1楼｜草地大量出现｜Lv.47<br>岩山隧道 1楼｜草地（全天）｜Lv.47｜30%<br>岩山隧道 1楼｜草地（全天）｜Lv.53｜4%<br>岩山隧道 地下1楼｜草地大量出现｜Lv.48<br>岩山隧道 地下1楼｜草地（全天）｜Lv.48｜30%</td>
        </tr>
        <tr>
            <td>105</td>
            <td><img src="https://www.serebii.net/pokemon/art/105.png"></td>
            <td>嘎啦嘎啦</td>
            <td>22号道路｜草地（夜晚）｜Lv.57｜5%<br>岩山隧道 地下1楼｜草地（全天）｜Lv.55｜5%<br>进化｜由卡拉卡拉升级（等级 28）</td>
        </tr>
        <tr>
            <td>106</td>
            <td><img src="https://www.serebii.net/pokemon/art/106.png"></td>
            <td>飞腿郎</td>
            <td>8号道路｜草地（白天）｜Lv.49｜20%<br>进化｜由无畏小子升级（攻击大于防御）（等级 20）</td>
        </tr>
        <tr>
            <td>107</td>
            <td><img src="https://www.serebii.net/pokemon/art/107.png"></td>
            <td>快拳郎</td>
            <td>8号道路｜草地（白天）｜Lv.47｜10%<br>进化｜由无畏小子升级（攻击小于防御）（等级 20）</td>
        </tr>
        <tr>
            <td>108</td>
            <td><img src="https://www.serebii.net/pokemon/art/108.png"></td>
            <td>大舌头</td>
            <td>44号道路｜草地（夜晚）｜Lv.40｜10%<br>44号道路｜草地（早晨）｜Lv.40｜15%<br>44号道路｜草地（白天）｜Lv.40｜11%<br>8号道路｜草地（夜晚）｜Lv.51｜5%</td>
        </tr>
        <tr>
            <td>109</td>
            <td><img src="https://www.serebii.net/pokemon/art/109.png"></td>
            <td>瓦斯弹</td>
            <td>9号道路｜草地（夜晚）｜Lv.49｜10%<br>烧焦塔 1楼｜草地（全天）｜Lv.20｜35%<br>烧焦塔 地下1楼｜草地（早晨）｜Lv.19｜40%<br>烧焦塔 地下1楼｜草地（白天/夜晚）｜Lv.19｜30%</td>
        </tr>
        <tr>
            <td>110</td>
            <td><img src="https://www.serebii.net/pokemon/art/110.png"></td>
            <td>双弹瓦斯</td>
            <td>14号道路｜草地（夜晚）｜Lv.54｜4%<br>进化｜由瓦斯弹升级（等级 35）</td>
        </tr>
        <tr>
            <td>111</td>
            <td><img src="https://www.serebii.net/pokemon/art/111.png"></td>
            <td>独角犀牛</td>
            <td>冠军之路 1楼｜草地（全天）｜Lv.47｜5%<br>冠军之路 2楼｜草地（全天）｜Lv.50｜8%<br>冠军之路 3楼｜草地（全天）｜Lv.50｜4%<br>白银山（达人带房间）｜草地（白天）｜Lv.65｜10%</td>
        </tr>
        <tr>
            <td>112</td>
            <td><img src="https://www.serebii.net/pokemon/art/112.png"></td>
            <td>钻角犀兽</td>
            <td>白银山（山腰）｜草地（夜晚）｜Lv.68｜10%<br>进化｜由独角犀牛升级（等级 42）</td>
        </tr>
        <tr>
            <td>113</td>
            <td><img src="https://www.serebii.net/pokemon/art/113.png"></td>
            <td>吉利蛋</td>
            <td>13号道路｜草地大量出现｜Lv.50<br>13号道路｜草地（全天）｜Lv.52｜1%<br>14号道路｜草地（全天）｜Lv.55｜1%<br>15号道路｜草地（全天）｜Lv.55｜1%<br>39号道路｜草地（夜晚）｜Lv.19｜20%<br>进化｜由小福蛋白天携带道具（浑圆之石）</td>
        </tr>
        <tr>
            <td>114</td>
            <td><img src="https://www.serebii.net/pokemon/art/114.png"></td>
            <td>蔓藤怪</td>
            <td>21号道路｜草地大量出现｜Lv.50<br>21号道路｜草地（全天）｜Lv.50｜20%<br>21号道路｜草地（早晨）｜Lv.55｜20%<br>21号道路｜草地（早晨）｜Lv.60｜9%<br>28号道路｜草地大量出现｜Lv.61<br>28号道路｜草地（全天）｜Lv.61｜30%<br>39号道路｜草地（白天）｜Lv.19｜20%<br>44号道路｜草地大量出现｜Lv.34<br>44号道路｜草地（夜晚）｜Lv.34｜20%<br>44号道路｜草地（早晨）｜Lv.34｜30%<br>44号道路｜草地（白天）｜Lv.34｜10%<br>白银山（外部·宝可梦中心附近）｜草地大量出现｜Lv.64<br>白银山（外部·宝可梦中心附近）｜草地（早晨）｜Lv.64｜30%<br>白银山（外部·宝可梦中心附近）｜草地（白天/夜晚）｜Lv.64｜20%</td>
        </tr>
        <tr>
            <td>115</td>
            <td><img src="https://www.serebii.net/pokemon/art/115.png"></td>
            <td>袋兽</td>
            <td>38号道路｜草地（夜晚）｜Lv.18｜20%<br>岩山隧道 地下1楼｜草地（夜晚）｜Lv.55｜4%<br>岩山隧道 地下1楼｜草地（早晨/白天）｜Lv.55｜5%</td>
        </tr>
        <tr>
            <td>116</td>
            <td><img src="https://www.serebii.net/pokemon/art/116.png"></td>
            <td>墨海马</td>
            <td>双子岛 地下4楼｜冲浪｜Lv.30–40｜30%<br>双子岛 地下4楼｜厉害钓竿｜Lv.40｜40%<br>双子岛 地下4楼｜好钓竿大量出现｜Lv.20<br>双子岛 地下4楼｜好钓竿｜Lv.20｜4%<br>漩涡岛 1楼｜冲浪｜Lv.10–30｜30%<br>漩涡岛 1楼｜厉害钓竿｜Lv.40｜40%<br>漩涡岛 1楼｜好钓竿大量出现｜Lv.20<br>漩涡岛 1楼｜好钓竿｜Lv.20｜4%<br>漩涡岛 地下2楼｜冲浪大量出现｜Lv.15–40<br>漩涡岛 地下2楼｜冲浪｜Lv.15–40｜60%<br>漩涡岛 地下2楼｜厉害钓竿｜Lv.40｜40%<br>漩涡岛 地下2楼｜好钓竿大量出现｜Lv.20<br>漩涡岛 地下2楼｜好钓竿｜Lv.20｜4%<br>缘朱市｜冲浪｜Lv.15–40｜5%<br>龙穴｜冲浪｜Lv.15–45｜30%</td>
        </tr>
        <tr>
            <td>117</td>
            <td><img src="https://www.serebii.net/pokemon/art/117.png"></td>
            <td>海刺龙</td>
            <td>35号道路｜冲浪｜Lv.15–40｜5%<br>双子岛 地下4楼｜厉害钓竿｜Lv.40｜5%<br>漩涡岛 1楼｜厉害钓竿｜Lv.40｜4%<br>漩涡岛 地下2楼｜冲浪｜Lv.15–40｜9%<br>漩涡岛 地下2楼｜冲浪｜Lv.30–40｜1%<br>漩涡岛 地下2楼｜厉害钓竿｜Lv.40｜4%<br>烟墨市｜冲浪｜Lv.5–45｜30%<br>进化｜由墨海马升级（等级 32）</td>
        </tr>
        <tr>
            <td>118</td>
            <td><img src="https://www.serebii.net/pokemon/art/118.png"></td>
            <td>角金鱼</td>
            <td>10号道路｜冲浪大量出现｜Lv.15–50<br>10号道路｜冲浪｜Lv.15–50｜60%<br>10号道路｜厉害钓竿｜Lv.40｜80%<br>10号道路｜好钓竿大量出现｜Lv.20<br>10号道路｜好钓竿｜Lv.20｜60%<br>10号道路｜旧钓竿｜Lv.10｜5%<br>24号道路｜冲浪大量出现｜Lv.10–55<br>24号道路｜冲浪｜Lv.10–55｜60%<br>24号道路｜厉害钓竿｜Lv.40｜80%<br>24号道路｜好钓竿大量出现｜Lv.40<br>24号道路｜旧钓竿｜Lv.10｜5%<br>25号道路｜冲浪大量出现｜Lv.10–50<br>25号道路｜冲浪｜Lv.10–50｜60%<br>25号道路｜厉害钓竿｜Lv.40｜80%<br>25号道路｜好钓竿大量出现｜Lv.40–60<br>25号道路｜旧钓竿｜Lv.10｜5%<br>34号道路｜冲浪｜Lv.15–40｜5%<br>42号道路｜冲浪大量出现｜Lv.15–40<br>42号道路｜冲浪｜Lv.10–40｜30%<br>42号道路｜冲浪｜Lv.15–40｜60%<br>42号道路｜厉害钓竿｜Lv.40｜80%<br>42号道路｜好钓竿大量出现｜Lv.20<br>42号道路｜好钓竿｜Lv.20｜60%<br>42号道路｜旧钓竿｜Lv.10｜5%<br>4号道路｜冲浪大量出现｜Lv.10–50<br>4号道路｜冲浪｜Lv.10–50｜60%<br>4号道路｜厉害钓竿｜Lv.40｜80%<br>4号道路｜好钓竿大量出现｜Lv.20<br>4号道路｜好钓竿｜Lv.20｜60%<br>4号道路｜旧钓竿｜Lv.10｜5%<br>9号道路｜冲浪大量出现｜Lv.15–50<br>9号道路｜冲浪｜Lv.15–50｜60%<br>9号道路｜厉害钓竿｜Lv.40｜80%<br>9号道路｜好钓竿大量出现｜Lv.20<br>9号道路｜好钓竿｜Lv.20｜60%<br>9号道路｜旧钓竿｜Lv.10｜5%<br>华蓝市｜冲浪大量出现｜Lv.40–50<br>华蓝市｜冲浪｜Lv.40–50｜90%<br>华蓝市｜厉害钓竿｜Lv.40｜80%<br>华蓝市｜好钓竿大量出现｜Lv.20<br>华蓝市｜好钓竿｜Lv.20｜60%<br>华蓝市｜旧钓竿｜Lv.10｜5%<br>华蓝洞窟 地下2楼｜好钓竿｜Lv.20｜44%<br>呆呆兽之井 1楼｜厉害钓竿｜Lv.40｜80%<br>呆呆兽之井 1楼｜好钓竿大量出现｜Lv.20<br>呆呆兽之井 1楼｜好钓竿｜Lv.20｜60%<br>呆呆兽之井 1楼｜旧钓竿｜Lv.10｜5%<br>呆呆兽之井 地下2楼｜厉害钓竿｜Lv.40｜80%<br>呆呆兽之井 地下2楼｜好钓竿大量出现｜Lv.20<br>呆呆兽之井 地下2楼｜好钓竿｜Lv.20｜60%<br>呆呆兽之井 地下2楼｜旧钓竿｜Lv.10｜5%<br>擂钵山 地下1楼｜冲浪大量出现｜Lv.15–40<br>擂钵山 地下1楼｜冲浪｜Lv.15–40｜60%<br>擂钵山 地下1楼｜厉害钓竿｜Lv.40｜80%<br>擂钵山 地下1楼｜好钓竿大量出现｜Lv.20<br>擂钵山 地下1楼｜好钓竿｜Lv.20｜60%<br>擂钵山 地下1楼｜旧钓竿｜Lv.10｜5%<br>擂钵山（瀑布上方房间）｜冲浪大量出现｜Lv.15–40<br>擂钵山（瀑布上方房间）｜冲浪｜Lv.15–40｜60%<br>擂钵山（瀑布上方房间）｜厉害钓竿｜Lv.40｜80%<br>擂钵山（瀑布上方房间）｜好钓竿大量出现｜Lv.20<br>擂钵山（瀑布上方房间）｜好钓竿｜Lv.20｜60%<br>擂钵山（瀑布上方房间）｜旧钓竿｜Lv.10｜5%<br>擂钵山（瀑布房间）｜冲浪大量出现｜Lv.15–40<br>擂钵山（瀑布房间）｜冲浪｜Lv.15–40｜60%<br>擂钵山（瀑布房间）｜厉害钓竿｜Lv.40｜80%<br>擂钵山（瀑布房间）｜好钓竿大量出现｜Lv.20<br>擂钵山（瀑布房间）｜好钓竿｜Lv.20｜60%<br>擂钵山（瀑布房间）｜旧钓竿｜Lv.10｜5%<br>狩猎地带（占位·未使用）｜厉害钓竿大量出现｜Lv.10–20<br>狩猎地带（占位·未使用）｜厉害钓竿｜Lv.10–20｜100%<br>狩猎地带（占位·未使用）｜好钓竿大量出现｜Lv.10–20<br>白银山 1楼｜冲浪｜Lv.30–40｜5%<br>白银山 1楼｜好钓竿｜Lv.20｜40%<br>白银山 1楼｜旧钓竿｜Lv.10｜5%<br>白银山 3楼｜冲浪｜Lv.30–40｜6%<br>白银山 3楼｜厉害钓竿｜Lv.40｜80%<br>白银山 3楼｜好钓竿大量出现｜Lv.20<br>白银山 3楼｜好钓竿｜Lv.20｜60%<br>白银山 3楼｜旧钓竿｜Lv.10｜5%<br>白银山 4楼｜冲浪｜Lv.30–40｜4%<br>白银山 4楼｜厉害钓竿｜Lv.40｜80%<br>白银山 4楼｜好钓竿大量出现｜Lv.20<br>白银山 4楼｜好钓竿｜Lv.20｜60%<br>白银山 4楼｜旧钓竿｜Lv.10｜5%<br>白银山（山顶雪地）｜冲浪｜Lv.30–40｜4%<br>白银山（山顶雪地）｜厉害钓竿｜Lv.40｜80%<br>白银山（山顶雪地）｜好钓竿大量出现｜Lv.20<br>白银山（山顶雪地）｜好钓竿｜Lv.20｜60%<br>白银山（山顶雪地）｜旧钓竿｜Lv.10｜5%<br>白银山（火焰鸟房间）｜冲浪｜Lv.30–40｜6%<br>白银山（火焰鸟房间）｜厉害钓竿｜Lv.40｜80%<br>白银山（火焰鸟房间）｜好钓竿大量出现｜Lv.20<br>白银山（火焰鸟房间）｜好钓竿｜Lv.20｜60%<br>白银山（火焰鸟房间）｜旧钓竿｜Lv.10｜5%<br>连接洞窟 1楼｜厉害钓竿｜Lv.40｜80%<br>连接洞窟 1楼｜好钓竿大量出现｜Lv.20<br>连接洞窟 1楼｜好钓竿｜Lv.20｜60%<br>连接洞窟 1楼｜旧钓竿｜Lv.10｜5%<br>连接洞窟 地下1楼｜厉害钓竿｜Lv.40｜80%<br>连接洞窟 地下1楼｜好钓竿大量出现｜Lv.20<br>连接洞窟 地下1楼｜好钓竿｜Lv.20｜60%<br>连接洞窟 地下1楼｜旧钓竿｜Lv.10｜5%<br>都城瀑布｜冲浪大量出现｜Lv.20–45<br>都城瀑布｜冲浪｜Lv.20–45｜60%<br>都城瀑布｜厉害钓竿｜Lv.40｜80%<br>都城瀑布｜好钓竿大量出现｜Lv.20<br>都城瀑布｜好钓竿｜Lv.20｜60%<br>都城瀑布｜旧钓竿｜Lv.10｜5%<br>黑暗洞穴（31号道路入口）｜厉害钓竿｜Lv.40｜80%<br>黑暗洞穴（31号道路入口）｜好钓竿大量出现｜Lv.20<br>黑暗洞穴（31号道路入口）｜好钓竿｜Lv.20｜60%<br>黑暗洞穴（31号道路入口）｜旧钓竿｜Lv.10｜5%<br>黑暗洞穴（45号道路入口）｜厉害钓竿｜Lv.40｜80%<br>黑暗洞穴（45号道路入口）｜好钓竿大量出现｜Lv.20<br>黑暗洞穴（45号道路入口）｜好钓竿｜Lv.20｜60%<br>黑暗洞穴（45号道路入口）｜旧钓竿｜Lv.10｜5%</td>
        </tr>
        <tr>
            <td>119</td>
            <td><img src="https://www.serebii.net/pokemon/art/119.png"></td>
            <td>金鱼王</td>
            <td>10号道路｜冲浪｜Lv.15–50｜5%<br>10号道路｜厉害钓竿｜Lv.40｜4%<br>24号道路｜冲浪｜Lv.10–55｜5%<br>24号道路｜厉害钓竿｜Lv.40｜4%<br>25号道路｜冲浪｜Lv.10–50｜5%<br>25号道路｜厉害钓竿｜Lv.40｜4%<br>42号道路｜冲浪｜Lv.15–40｜1%<br>42号道路｜厉害钓竿｜Lv.40｜4%<br>4号道路｜冲浪｜Lv.10–50｜5%<br>4号道路｜厉害钓竿｜Lv.40｜4%<br>9号道路｜冲浪｜Lv.15–50｜5%<br>9号道路｜厉害钓竿｜Lv.40｜4%<br>华蓝市｜冲浪｜Lv.40–50｜5%<br>华蓝市｜厉害钓竿｜Lv.40｜4%<br>呆呆兽之井 1楼｜厉害钓竿｜Lv.40｜4%<br>呆呆兽之井 地下2楼｜厉害钓竿｜Lv.40｜4%<br>擂钵山 地下1楼｜冲浪｜Lv.15–40｜4%<br>擂钵山 地下1楼｜冲浪｜Lv.15–50｜1%<br>擂钵山 地下1楼｜厉害钓竿｜Lv.40｜4%<br>擂钵山（瀑布上方房间）｜冲浪｜Lv.20–40｜4%<br>擂钵山（瀑布上方房间）｜冲浪｜Lv.20–50｜1%<br>擂钵山（瀑布上方房间）｜厉害钓竿｜Lv.40｜4%<br>擂钵山（瀑布房间）｜冲浪｜Lv.15–40｜5%<br>擂钵山（瀑布房间）｜厉害钓竿｜Lv.40｜4%<br>栎树林｜冲浪｜Lv.10–40｜5%<br>白银山 1楼｜冲浪大量出现｜Lv.30–40<br>白银山 1楼｜冲浪｜Lv.30–40｜60%<br>白银山 1楼｜冲浪｜Lv.50｜1%<br>白银山 1楼｜厉害钓竿｜Lv.40｜56%<br>白银山 1楼｜好钓竿｜Lv.20｜16%<br>白银山 3楼｜冲浪大量出现｜Lv.30–40<br>白银山 3楼｜冲浪｜Lv.30–40｜60%<br>白银山 3楼｜厉害钓竿｜Lv.40｜4%<br>白银山 4楼｜冲浪大量出现｜Lv.30–40<br>白银山 4楼｜冲浪｜Lv.30–40｜60%<br>白银山 4楼｜冲浪｜Lv.35–45｜30%<br>白银山 4楼｜厉害钓竿｜Lv.40｜4%<br>白银山（山顶雪地）｜冲浪大量出现｜Lv.30–40<br>白银山（山顶雪地）｜冲浪｜Lv.30–40｜60%<br>白银山（山顶雪地）｜冲浪｜Lv.35–45｜30%<br>白银山（山顶雪地）｜厉害钓竿｜Lv.40｜4%<br>白银山（火焰鸟房间）｜冲浪大量出现｜Lv.30–40<br>白银山（火焰鸟房间）｜冲浪｜Lv.30–40｜60%<br>白银山（火焰鸟房间）｜厉害钓竿｜Lv.40｜4%<br>连接洞窟 1楼｜厉害钓竿｜Lv.40｜4%<br>连接洞窟 地下1楼｜厉害钓竿｜Lv.40｜4%<br>都城瀑布｜厉害钓竿｜Lv.40｜4%<br>黑暗洞穴（31号道路入口）｜厉害钓竿｜Lv.40｜4%<br>黑暗洞穴（45号道路入口）｜厉害钓竿｜Lv.40｜4%<br>进化｜由角金鱼升级（等级 33）</td>
        </tr>
        <tr>
            <td>120</td>
            <td><img src="https://www.serebii.net/pokemon/art/120.png"></td>
            <td>海星星</td>
            <td>19号道路｜好钓竿大量出现｜Lv.20<br>34号道路｜好钓竿大量出现｜Lv.20<br>40号道路｜好钓竿大量出现｜Lv.20<br>47号道路｜冲浪｜Lv.15–40｜10%<br>吉花市｜好钓竿大量出现｜Lv.40<br>呆呆兽之井 1楼｜冲浪｜Lv.5–40｜5%<br>浅葱市｜好钓竿大量出现｜Lv.20<br>湛蓝市｜好钓竿大量出现｜Lv.20<br>连接洞窟 地下2楼｜好钓竿大量出现｜Lv.20</td>
        </tr>
        <tr>
            <td>121</td>
            <td><img src="https://www.serebii.net/pokemon/art/121.png"></td>
            <td>宝石海星</td>
            <td>呆呆兽之井 1楼｜冲浪｜Lv.5–40｜5%<br>进化｜由海星星使用道具（水之石）</td>
        </tr>
        <tr>
            <td>122</td>
            <td><img src="https://www.serebii.net/pokemon/art/122.png"></td>
            <td>魔墙人偶*</td>
            <td>21号道路｜草地（早晨/夜晚）｜Lv.60｜5%<br>21号道路｜草地（白天）｜Lv.60｜10%<br>33号道路｜草地（夜晚）｜Lv.9｜10%<br>进化｜由魔尼尼*升级并学会招式（模仿）</td>
        </tr>
        <tr>
            <td>123</td>
            <td><img src="https://www.serebii.net/pokemon/art/123.png"></td>
            <td>飞天螳螂</td>
            <td>阿露福遗迹（外部）｜草地（白天）｜Lv.27｜10%</td>
        </tr>
        <tr>
            <td>124</td>
            <td><img src="https://www.serebii.net/pokemon/art/124.png"></td>
            <td>迷唇姐</td>
            <td>冰雪小径 1楼｜草地（早晨/夜晚）｜Lv.42｜5%<br>冰雪小径 1楼｜草地（白天）｜Lv.42｜10%<br>冰雪小径 地下1楼｜草地（早晨/夜晚）｜Lv.42｜5%<br>冰雪小径 地下1楼｜草地（白天）｜Lv.42｜10%<br>冰雪小径 地下2楼｜草地（早晨/夜晚）｜Lv.42｜5%<br>冰雪小径 地下2楼｜草地（白天）｜Lv.42｜10%<br>冰雪小径 地下3楼｜草地（早晨/夜晚）｜Lv.42｜4%<br>冰雪小径 地下3楼｜草地（白天）｜Lv.42｜9%<br>双子岛 地下4楼｜草地（全天）｜Lv.60｜10%<br>双子岛 地下4楼｜草地（全天）｜Lv.65｜2%<br>阿露福遗迹（外部）｜草地（白天）｜Lv.27｜10%<br>进化｜由迷唇娃升级（等级 30）</td>
        </tr>
        <tr>
            <td>125</td>
            <td><img src="https://www.serebii.net/pokemon/art/125.png"></td>
            <td>电击兽</td>
            <td>10号道路｜草地（早晨/夜晚）｜Lv.54｜5%<br>10号道路｜草地（白天）｜Lv.54｜9%<br>阿露福遗迹（外部）｜草地（白天）｜Lv.27｜10%<br>进化｜由电击怪升级（等级 30）</td>
        </tr>
        <tr>
            <td>126</td>
            <td><img src="https://www.serebii.net/pokemon/art/126.png"></td>
            <td>鸭嘴火兽</td>
            <td>烧焦塔 地下1楼｜草地（早晨/夜晚）｜Lv.20｜5%<br>烧焦塔 地下1楼｜草地（白天）｜Lv.20｜10%<br>阿露福遗迹（外部）｜草地（白天）｜Lv.27｜20%<br>进化｜由鸭嘴宝宝升级（等级 30）</td>
        </tr>
        <tr>
            <td>127</td>
            <td><img src="https://www.serebii.net/pokemon/art/127.png"></td>
            <td>凯罗斯</td>
            <td>阿露福遗迹（外部）｜草地（夜晚）｜Lv.27｜20%</td>
        </tr>
        <tr>
            <td>128</td>
            <td><img src="https://www.serebii.net/pokemon/art/128.png"></td>
            <td>肯泰罗</td>
            <td>38号道路｜草地（全天）｜Lv.20｜4%<br>39号道路｜草地（全天）｜Lv.20｜5%<br>48号道路｜草地大量出现｜Lv.25<br>48号道路｜草地（全天）｜Lv.20｜20%<br>48号道路｜草地（全天）｜Lv.24｜1%<br>阿露福遗迹（外部）｜草地（夜晚）｜Lv.27｜10%</td>
        </tr>
        <tr>
            <td>129</td>
            <td><img src="https://www.serebii.net/pokemon/art/129.png"></td>
            <td>鲤鱼王</td>
            <td>10号道路｜厉害钓竿大量出现｜Lv.40<br>10号道路｜厉害钓竿｜Lv.40｜16%<br>10号道路｜好钓竿｜Lv.20｜40%<br>10号道路｜旧钓竿｜Lv.10｜95%<br>12号道路｜厉害钓竿｜Lv.40｜16%<br>12号道路｜好钓竿｜Lv.20｜40%<br>12号道路｜旧钓竿｜Lv.10｜95%<br>13号道路｜厉害钓竿大量出现｜Lv.40<br>13号道路｜厉害钓竿｜Lv.40｜16%<br>13号道路｜旧钓竿｜Lv.10｜95%<br>19号道路｜厉害钓竿大量出现｜Lv.40<br>19号道路｜好钓竿｜Lv.20｜40%<br>19号道路｜旧钓竿｜Lv.10｜95%<br>20号道路｜厉害钓竿大量出现｜Lv.40<br>20号道路｜好钓竿｜Lv.20｜40%<br>20号道路｜旧钓竿｜Lv.10｜95%<br>21号道路｜厉害钓竿大量出现｜Lv.40<br>21号道路｜好钓竿｜Lv.20｜40%<br>21号道路｜旧钓竿｜Lv.10｜95%<br>22号道路｜厉害钓竿大量出现｜Lv.40<br>22号道路｜厉害钓竿｜Lv.40｜16%<br>22号道路｜好钓竿｜Lv.20｜40%<br>22号道路｜旧钓竿｜Lv.10｜95%<br>24号道路｜厉害钓竿大量出现｜Lv.40<br>24号道路｜厉害钓竿｜Lv.40｜16%<br>24号道路｜旧钓竿｜Lv.10｜95%<br>25号道路｜厉害钓竿大量出现｜Lv.40<br>25号道路｜厉害钓竿｜Lv.40｜16%<br>25号道路｜旧钓竿｜Lv.10｜95%<br>26号道路｜厉害钓竿大量出现｜Lv.40<br>26号道路｜好钓竿｜Lv.20｜40%<br>26号道路｜旧钓竿｜Lv.10｜95%<br>27号道路｜厉害钓竿大量出现｜Lv.40<br>27号道路｜好钓竿｜Lv.20｜40%<br>27号道路｜旧钓竿｜Lv.10｜95%<br>28号道路｜厉害钓竿大量出现｜Lv.40<br>28号道路｜厉害钓竿｜Lv.40｜16%<br>28号道路｜好钓竿｜Lv.20｜40%<br>28号道路｜旧钓竿｜Lv.10｜95%<br>30号道路｜厉害钓竿大量出现｜Lv.40<br>30号道路｜厉害钓竿｜Lv.40｜16%<br>31号道路｜厉害钓竿大量出现｜Lv.40<br>31号道路｜厉害钓竿｜Lv.40｜16%<br>32号道路｜厉害钓竿｜Lv.40｜16%<br>32号道路｜好钓竿｜Lv.20｜40%<br>34号道路｜厉害钓竿大量出现｜Lv.40<br>34号道路｜好钓竿｜Lv.20｜40%<br>34号道路｜旧钓竿｜Lv.10｜95%<br>35号道路｜厉害钓竿大量出现｜Lv.40<br>35号道路｜厉害钓竿｜Lv.40｜16%<br>35号道路｜好钓竿｜Lv.20｜40%<br>35号道路｜旧钓竿｜Lv.10｜95%<br>40号道路｜厉害钓竿大量出现｜Lv.40<br>40号道路｜好钓竿｜Lv.20｜40%<br>40号道路｜旧钓竿｜Lv.10｜95%<br>41号道路｜厉害钓竿大量出现｜Lv.40<br>41号道路｜好钓竿｜Lv.20｜40%<br>41号道路｜旧钓竿｜Lv.10｜95%<br>42号道路｜厉害钓竿大量出现｜Lv.40<br>42号道路｜厉害钓竿｜Lv.40｜16%<br>42号道路｜好钓竿｜Lv.20｜40%<br>42号道路｜旧钓竿｜Lv.10｜95%<br>43号道路｜冲浪大量出现｜Lv.15–40<br>43号道路｜冲浪｜Lv.15–40｜60%<br>43号道路｜厉害钓竿大量出现｜Lv.40<br>43号道路｜厉害钓竿｜Lv.40｜16%<br>43号道路｜好钓竿｜Lv.20｜40%<br>43号道路｜旧钓竿｜Lv.10｜95%<br>44号道路｜厉害钓竿｜Lv.40｜16%<br>44号道路｜好钓竿｜Lv.20｜40%<br>44号道路｜旧钓竿｜Lv.10｜95%<br>45号道路｜冲浪大量出现｜Lv.15–40<br>45号道路｜冲浪｜Lv.15–40｜60%<br>45号道路｜冲浪｜Lv.2–40｜5%<br>45号道路｜厉害钓竿大量出现｜Lv.40<br>45号道路｜厉害钓竿｜Lv.40｜16%<br>45号道路｜好钓竿｜Lv.20｜40%<br>45号道路｜旧钓竿｜Lv.10｜95%<br>47号道路｜厉害钓竿大量出现｜Lv.40<br>47号道路｜好钓竿｜Lv.20｜40%<br>47号道路｜旧钓竿｜Lv.10｜95%<br>4号道路｜厉害钓竿大量出现｜Lv.40<br>4号道路｜厉害钓竿｜Lv.40｜16%<br>4号道路｜好钓竿｜Lv.20｜40%<br>4号道路｜旧钓竿｜Lv.10｜95%<br>6号道路｜厉害钓竿大量出现｜Lv.40<br>6号道路｜厉害钓竿｜Lv.40｜16%<br>6号道路｜好钓竿｜Lv.20｜40%<br>6号道路｜旧钓竿｜Lv.10｜95%<br>9号道路｜厉害钓竿大量出现｜Lv.40<br>9号道路｜厉害钓竿｜Lv.40｜16%<br>9号道路｜好钓竿｜Lv.20｜40%<br>9号道路｜旧钓竿｜Lv.10｜95%<br>华蓝市｜厉害钓竿大量出现｜Lv.40<br>华蓝市｜厉害钓竿｜Lv.40｜16%<br>华蓝市｜好钓竿｜Lv.20｜40%<br>华蓝市｜旧钓竿｜Lv.10｜95%<br>华蓝洞窟 1楼｜厉害钓竿大量出现｜Lv.40<br>华蓝洞窟 地下1楼｜厉害钓竿大量出现｜Lv.40<br>华蓝洞窟 地下2楼｜厉害钓竿大量出现｜Lv.40<br>华蓝洞窟 地下2楼｜好钓竿｜Lv.20｜15%<br>华蓝洞窟 地下2楼｜旧钓竿｜Lv.10｜100%<br>双子岛 地下4楼｜厉害钓竿大量出现｜Lv.40<br>双子岛 地下4楼｜好钓竿｜Lv.20｜40%<br>双子岛 地下4楼｜旧钓竿｜Lv.10｜95%<br>吉花市｜厉害钓竿大量出现｜Lv.40<br>呆呆兽之井 1楼｜厉害钓竿大量出现｜Lv.40<br>呆呆兽之井 1楼｜厉害钓竿｜Lv.40｜16%<br>呆呆兽之井 1楼｜好钓竿｜Lv.20｜40%<br>呆呆兽之井 1楼｜旧钓竿｜Lv.10｜95%<br>呆呆兽之井 地下2楼｜厉害钓竿大量出现｜Lv.40<br>呆呆兽之井 地下2楼｜厉害钓竿｜Lv.40｜16%<br>呆呆兽之井 地下2楼｜好钓竿｜Lv.20｜40%<br>呆呆兽之井 地下2楼｜旧钓竿｜Lv.10｜95%<br>常磐市｜厉害钓竿大量出现｜Lv.40<br>常磐市｜厉害钓竿｜Lv.40｜16%<br>常磐市｜好钓竿｜Lv.20｜40%<br>常磐市｜旧钓竿｜Lv.10｜95%<br>愤怒之湖｜冲浪大量出现｜Lv.10–40<br>愤怒之湖｜冲浪｜Lv.10–40｜60%<br>愤怒之湖｜厉害钓竿大量出现｜Lv.40<br>愤怒之湖｜厉害钓竿｜Lv.40｜59%<br>愤怒之湖｜好钓竿｜Lv.20｜96%<br>愤怒之湖｜旧钓竿｜Lv.10｜100%<br>擂钵山 地下1楼｜厉害钓竿大量出现｜Lv.40<br>擂钵山 地下1楼｜厉害钓竿｜Lv.40｜16%<br>擂钵山 地下1楼｜好钓竿｜Lv.20｜40%<br>擂钵山 地下1楼｜旧钓竿｜Lv.10｜95%<br>擂钵山（瀑布上方房间）｜厉害钓竿大量出现｜Lv.40<br>擂钵山（瀑布上方房间）｜厉害钓竿｜Lv.40｜16%<br>擂钵山（瀑布上方房间）｜好钓竿｜Lv.20｜40%<br>擂钵山（瀑布上方房间）｜旧钓竿｜Lv.10｜95%<br>擂钵山（瀑布房间）｜厉害钓竿大量出现｜Lv.40<br>擂钵山（瀑布房间）｜厉害钓竿｜Lv.40｜16%<br>擂钵山（瀑布房间）｜好钓竿｜Lv.20｜40%<br>擂钵山（瀑布房间）｜旧钓竿｜Lv.10｜95%<br>断崖之门｜厉害钓竿大量出现｜Lv.40<br>断崖之门｜厉害钓竿｜Lv.40｜80%<br>断崖之门｜好钓竿大量出现｜Lv.20<br>断崖之门｜好钓竿｜Lv.20｜95%<br>断崖之门｜旧钓竿｜Lv.10｜100%<br>月见山（外部·皮皮活跃时）｜厉害钓竿｜Lv.40｜4%<br>月见山（外部·皮皮活跃时）｜好钓竿大量出现｜Lv.20<br>月见山（外部·皮皮活跃时）｜好钓竿｜Lv.20｜4%<br>月见山（外部·皮皮活跃时）｜旧钓竿｜Lv.10｜4%<br>月见山（外部）｜冲浪｜Lv.35–40｜5%<br>月见山（外部）｜厉害钓竿大量出现｜Lv.40<br>月见山（外部）｜好钓竿｜Lv.20｜80%<br>月见山（外部）｜旧钓竿｜Lv.10｜100%<br>枯叶市｜厉害钓竿大量出现｜Lv.40<br>枯叶市｜好钓竿｜Lv.20｜40%<br>枯叶市｜旧钓竿｜Lv.10｜95%<br>栎树林｜厉害钓竿大量出现｜Lv.40<br>栎树林｜厉害钓竿｜Lv.40｜16%<br>栎树林｜好钓竿｜Lv.20｜40%<br>栎树林｜旧钓竿｜Lv.10｜95%<br>桔梗市｜厉害钓竿｜Lv.40｜16%<br>桔梗市｜好钓竿｜Lv.20｜40%<br>浅红市｜冲浪大量出现｜Lv.40–55<br>浅红市｜冲浪｜Lv.40–55｜65%<br>浅红市｜厉害钓竿大量出现｜Lv.40<br>浅红市｜厉害钓竿｜Lv.40｜45%<br>浅红市｜好钓竿｜Lv.20｜81%<br>浅红市｜旧钓竿｜Lv.10｜100%<br>浅葱市｜厉害钓竿大量出现｜Lv.40<br>浅葱市｜好钓竿｜Lv.20｜40%<br>浅葱市｜旧钓竿｜Lv.10｜95%<br>湛蓝市｜厉害钓竿大量出现｜Lv.40<br>湛蓝市｜好钓竿｜Lv.20｜40%<br>湛蓝市｜旧钓竿｜Lv.10｜95%<br>漩涡岛 1楼｜厉害钓竿大量出现｜Lv.40<br>漩涡岛 1楼｜好钓竿｜Lv.20｜40%<br>漩涡岛 1楼｜旧钓竿｜Lv.10｜95%<br>漩涡岛 地下2楼｜厉害钓竿大量出现｜Lv.40<br>漩涡岛 地下2楼｜好钓竿｜Lv.20｜40%<br>漩涡岛 地下2楼｜旧钓竿｜Lv.10｜95%<br>烟墨市｜冲浪大量出现｜Lv.10–45<br>烟墨市｜冲浪｜Lv.10–45｜60%<br>烟墨市｜厉害钓竿大量出现｜Lv.40<br>烟墨市｜厉害钓竿｜Lv.40｜16%<br>烟墨市｜好钓竿｜Lv.20｜40%<br>烟墨市｜旧钓竿｜Lv.10｜95%<br>狩猎地带（占位·未使用）｜冲浪大量出现｜Lv.10–45<br>狩猎地带（占位·未使用）｜冲浪｜Lv.10–45｜65%<br>白银山 1楼｜厉害钓竿大量出现｜Lv.40<br>白银山 1楼｜好钓竿｜Lv.20｜44%<br>白银山 1楼｜旧钓竿｜Lv.10｜95%<br>白银山 3楼｜厉害钓竿大量出现｜Lv.40<br>白银山 3楼｜厉害钓竿｜Lv.40｜16%<br>白银山 3楼｜好钓竿｜Lv.20｜40%<br>白银山 3楼｜旧钓竿｜Lv.10｜95%<br>白银山 4楼｜厉害钓竿大量出现｜Lv.40<br>白银山 4楼｜厉害钓竿｜Lv.40｜16%<br>白银山 4楼｜好钓竿｜Lv.20｜40%<br>白银山 4楼｜旧钓竿｜Lv.10｜95%<br>白银山（外部·宝可梦中心附近）｜厉害钓竿大量出现｜Lv.40<br>白银山（外部·宝可梦中心附近）｜厉害钓竿｜Lv.40｜16%<br>白银山（外部·宝可梦中心附近）｜好钓竿｜Lv.20｜40%<br>白银山（外部·宝可梦中心附近）｜旧钓竿｜Lv.10｜95%<br>白银山（山顶雪地）｜厉害钓竿大量出现｜Lv.40<br>白银山（山顶雪地）｜厉害钓竿｜Lv.40｜16%<br>白银山（山顶雪地）｜好钓竿｜Lv.20｜40%<br>白银山（山顶雪地）｜旧钓竿｜Lv.10｜95%<br>白银山（火焰鸟房间）｜厉害钓竿大量出现｜Lv.40<br>白银山（火焰鸟房间）｜厉害钓竿｜Lv.40｜16%<br>白银山（火焰鸟房间）｜好钓竿｜Lv.20｜40%<br>白银山（火焰鸟房间）｜旧钓竿｜Lv.10｜95%<br>真新镇｜厉害钓竿大量出现｜Lv.40<br>真新镇｜好钓竿｜Lv.20｜40%<br>真新镇｜旧钓竿｜Lv.10｜95%<br>红莲岛｜厉害钓竿大量出现｜Lv.40<br>红莲岛｜好钓竿｜Lv.20｜40%<br>红莲岛｜旧钓竿｜Lv.10｜95%<br>缘朱市｜厉害钓竿大量出现｜Lv.40<br>缘朱市｜厉害钓竿｜Lv.40｜16%<br>缘朱市｜好钓竿｜Lv.20｜40%<br>缘朱市｜旧钓竿｜Lv.10｜95%<br>若叶镇｜厉害钓竿大量出现｜Lv.40<br>连接洞窟 1楼｜厉害钓竿大量出现｜Lv.40<br>连接洞窟 1楼｜厉害钓竿｜Lv.40｜16%<br>连接洞窟 1楼｜好钓竿｜Lv.20｜40%<br>连接洞窟 1楼｜旧钓竿｜Lv.10｜95%<br>连接洞窟 地下1楼｜厉害钓竿大量出现｜Lv.40<br>连接洞窟 地下1楼｜厉害钓竿｜Lv.40｜16%<br>连接洞窟 地下1楼｜好钓竿｜Lv.20｜40%<br>连接洞窟 地下1楼｜旧钓竿｜Lv.10｜95%<br>连接洞窟 地下2楼｜厉害钓竿大量出现｜Lv.40<br>连接洞窟 地下2楼｜好钓竿｜Lv.20｜40%<br>连接洞窟 地下2楼｜旧钓竿｜Lv.10｜95%<br>都城瀑布｜厉害钓竿大量出现｜Lv.40<br>都城瀑布｜厉害钓竿｜Lv.40｜16%<br>都城瀑布｜好钓竿｜Lv.20｜40%<br>都城瀑布｜旧钓竿｜Lv.10｜95%<br>阿露福遗迹（外部）｜冲浪｜Lv.10–40｜5%<br>阿露福遗迹（外部）｜厉害钓竿大量出现｜Lv.40<br>阿露福遗迹（外部）｜厉害钓竿｜Lv.40｜16%<br>黑暗洞穴（31号道路入口）｜冲浪大量出现｜Lv.10–40<br>黑暗洞穴（31号道路入口）｜冲浪｜Lv.10–40｜60%<br>黑暗洞穴（31号道路入口）｜厉害钓竿大量出现｜Lv.40<br>黑暗洞穴（31号道路入口）｜厉害钓竿｜Lv.40｜16%<br>黑暗洞穴（31号道路入口）｜好钓竿｜Lv.20｜40%<br>黑暗洞穴（31号道路入口）｜旧钓竿｜Lv.10｜95%<br>黑暗洞穴（45号道路入口）｜冲浪大量出现｜Lv.10–40<br>黑暗洞穴（45号道路入口）｜冲浪｜Lv.10–40｜60%<br>黑暗洞穴（45号道路入口）｜冲浪｜Lv.2–40｜5%<br>黑暗洞穴（45号道路入口）｜厉害钓竿大量出现｜Lv.40<br>黑暗洞穴（45号道路入口）｜厉害钓竿｜Lv.40｜16%<br>黑暗洞穴（45号道路入口）｜好钓竿｜Lv.20｜40%<br>黑暗洞穴（45号道路入口）｜旧钓竿｜Lv.10｜95%<br>龙穴｜冲浪大量出现｜Lv.15–45<br>龙穴｜冲浪｜Lv.15–45｜60%<br>龙穴｜厉害钓竿大量出现｜Lv.40<br>龙穴｜厉害钓竿｜Lv.40｜56%<br>龙穴｜好钓竿｜Lv.20｜96%<br>龙穴｜旧钓竿｜Lv.10｜100%</td>
        </tr>
        <tr>
            <td>130</td>
            <td><img src="https://www.serebii.net/pokemon/art/130.png"></td>
            <td>暴鲤龙</td>
            <td>32号道路｜冲浪｜Lv.15–40｜5%<br>华蓝洞窟 1楼｜厉害钓竿｜Lv.40｜20%<br>华蓝洞窟 地下1楼｜厉害钓竿｜Lv.40｜20%<br>华蓝洞窟 地下2楼｜厉害钓竿｜Lv.40｜20%<br>双子岛 地下4楼｜厉害钓竿｜Lv.40｜40%<br>愤怒之湖｜冲浪｜Lv.10–40｜9%<br>愤怒之湖｜厉害钓竿｜Lv.40｜41%<br>愤怒之湖｜好钓竿大量出现｜Lv.20<br>愤怒之湖｜好钓竿｜Lv.20｜4%<br>浅红市｜厉害钓竿｜Lv.40｜40%<br>浅红市｜好钓竿大量出现｜Lv.20<br>浅红市｜好钓竿｜Lv.20｜4%<br>白银山 1楼｜厉害钓竿｜Lv.40｜44%<br>白银山 1楼｜好钓竿大量出现｜Lv.20<br>进化｜由鲤鱼王升级（等级 20）</td>
        </tr>
        <tr>
            <td>131</td>
            <td><img src="https://www.serebii.net/pokemon/art/131.png"></td>
            <td>拉普拉斯</td>
            <td>桔梗市｜冲浪｜Lv.15–40｜5%</td>
        </tr>
        <tr>
            <td>132</td>
            <td><img src="https://www.serebii.net/pokemon/art/132.png"></td>
            <td>百变怪</td>
            <td>29号道路｜草地（夜晚）｜Lv.3｜10%<br>34号道路｜草地（全天）｜Lv.14｜5%<br>35号道路｜草地（全天）｜Lv.16｜4%<br>47号道路｜草地大量出现｜Lv.41<br>47号道路｜草地（全天）｜Lv.43｜10%<br>47号道路｜草地（夜晚）｜Lv.41｜10%<br>47号道路｜草地（早晨/白天）｜Lv.41｜20%<br>47号道路｜草地（早晨）｜Lv.40｜1%<br>47号道路｜草地（早晨）｜Lv.42｜10%<br>华蓝洞窟 1楼｜草地（全天）｜Lv.60｜10%<br>华蓝洞窟 地下1楼｜草地（全天）｜Lv.60｜10%<br>华蓝洞窟 地下2楼｜草地（全天）｜Lv.45｜10%</td>
        </tr>
        <tr>
            <td>133</td>
            <td><img src="https://www.serebii.net/pokemon/art/133.png"></td>
            <td>伊布</td>
            <td>29号道路｜草地（夜晚）｜Lv.2｜5%<br>29号道路｜草地（夜晚）｜Lv.4｜4%</td>
        </tr>
        <tr>
            <td>134</td>
            <td><img src="https://www.serebii.net/pokemon/art/134.png"></td>
            <td>水伊布</td>
            <td>1号道路｜草地（白天）｜Lv.53｜5%<br>进化｜由伊布使用道具（水之石）</td>
        </tr>
        <tr>
            <td>135</td>
            <td><img src="https://www.serebii.net/pokemon/art/135.png"></td>
            <td>雷伊布</td>
            <td>2号道路（南·常磐森林下方）｜草地（白天）｜Lv.56｜5%<br>进化｜由伊布使用道具（雷之石）</td>
        </tr>
        <tr>
            <td>136</td>
            <td><img src="https://www.serebii.net/pokemon/art/136.png"></td>
            <td>火伊布</td>
            <td>4号道路｜草地（白天）｜Lv.50｜10%<br>进化｜由伊布使用道具（火之石）</td>
        </tr>
        <tr>
            <td>137</td>
            <td><img src="https://www.serebii.net/pokemon/art/137.png"></td>
            <td>多边兽</td>
            <td>4号道路｜草地（白天）｜Lv.50｜20%</td>
        </tr>
        <tr>
            <td>138</td>
            <td><img src="https://www.serebii.net/pokemon/art/138.png"></td>
            <td>菊石兽</td>
            <td>5号道路｜草地（白天）｜Lv.50｜10%<br>6号道路｜冲浪｜Lv.10–50｜5%<br>冠军之路 3楼｜碎岩｜Lv.20｜90%</td>
        </tr>
        <tr>
            <td>139</td>
            <td><img src="https://www.serebii.net/pokemon/art/139.png"></td>
            <td>多刺菊石兽</td>
            <td>9号道路｜冲浪｜Lv.15–50｜5%<br>进化｜由菊石兽升级（等级 40）</td>
        </tr>
        <tr>
            <td>140</td>
            <td><img src="https://www.serebii.net/pokemon/art/140.png"></td>
            <td>化石盔</td>
            <td>4号道路｜冲浪｜Lv.10–50｜5%<br>冠军之路 3楼｜碎岩｜Lv.20｜10%</td>
        </tr>
        <tr>
            <td>141</td>
            <td><img src="https://www.serebii.net/pokemon/art/141.png"></td>
            <td>镰刀盔</td>
            <td>26号道路｜冲浪｜Lv.30–40｜5%<br>进化｜由化石盔升级（等级 40）</td>
        </tr>
        <tr>
            <td>142</td>
            <td><img src="https://www.serebii.net/pokemon/art/142.png"></td>
            <td>化石翼龙</td>
            <td>白银山（山顶雪地）｜草地（夜晚）｜Lv.66｜10%</td>
        </tr>
        <tr>
            <td>143</td>
            <td><img src="https://www.serebii.net/pokemon/art/143.png"></td>
            <td>卡比兽</td>
            <td>白银山（达人带房间）｜草地（夜晚）｜Lv.67｜10%<br>进化｜由小卡比兽亲密度</td>
        </tr>
        <tr>
            <td>144</td>
            <td><img src="https://www.serebii.net/pokemon/art/144.png"></td>
            <td>急冻鸟</td>
            <td>白银山（山腰）｜草地（夜晚）｜Lv.72｜5%</td>
        </tr>
        <tr>
            <td>145</td>
            <td><img src="https://www.serebii.net/pokemon/art/145.png"></td>
            <td>闪电鸟</td>
            <td>白银山 1楼｜草地（夜晚）｜Lv.70｜5%</td>
        </tr>
        <tr>
            <td>146</td>
            <td><img src="https://www.serebii.net/pokemon/art/146.png"></td>
            <td>火焰鸟</td>
            <td>白银山（外部·宝可梦中心附近）｜草地（夜晚）｜Lv.66｜5%</td>
        </tr>
        <tr>
            <td>147</td>
            <td><img src="https://www.serebii.net/pokemon/art/147.png"></td>
            <td>迷你龙</td>
            <td>白银山 4楼｜冲浪｜Lv.30–40｜5%<br>都城瀑布｜冲浪｜Lv.20–45｜4%<br>龙穴｜冲浪｜Lv.15–45｜4%<br>龙穴｜厉害钓竿｜Lv.40｜40%<br>龙穴｜好钓竿大量出现｜Lv.20<br>龙穴｜好钓竿｜Lv.20｜4%</td>
        </tr>
        <tr>
            <td>148</td>
            <td><img src="https://www.serebii.net/pokemon/art/148.png"></td>
            <td>哈克龙</td>
            <td>25号道路｜冲浪｜Lv.5–50｜30%<br>断崖之门｜冲浪｜Lv.30–40｜5%<br>烟墨市｜冲浪｜Lv.2–45｜5%<br>龙穴｜厉害钓竿｜Lv.40｜4%<br>进化｜由迷你龙升级（等级 30）</td>
        </tr>
        <tr>
            <td>149</td>
            <td><img src="https://www.serebii.net/pokemon/art/149.png"></td>
            <td>快龙</td>
            <td>白银山（外部·宝可梦中心附近）｜草地（白天）｜Lv.65｜10%<br>进化｜由哈克龙升级（等级 55）</td>
        </tr>
        <tr>
            <td>150</td>
            <td><img src="https://www.serebii.net/pokemon/art/150.png"></td>
            <td>超梦</td>
            <td>华蓝洞窟 地下1楼｜草地（夜晚）｜Lv.75｜1%</td>
        </tr>
        <tr>
            <td>151</td>
            <td><img src="https://www.serebii.net/pokemon/art/151.png"></td>
            <td>梦幻</td>
            <td>29号道路｜草地（夜晚）｜Lv.4｜1%<br>华蓝洞窟 地下2楼｜草地（全天）｜Lv.50｜1%</td>
        </tr>
        <tr>
            <td>152</td>
            <td><img src="https://www.serebii.net/pokemon/art/152.png"></td>
            <td>菊草叶</td>
            <td>30号道路｜草地（早晨）｜Lv.4｜10%<br>34号道路｜草地（夜晚）｜Lv.12｜10%<br>栎树林｜草地（全天）｜Lv.8｜10%</td>
        </tr>
        <tr>
            <td>153</td>
            <td><img src="https://www.serebii.net/pokemon/art/153.png"></td>
            <td>月桂叶</td>
            <td>37号道路｜草地（夜晚）｜Lv.20｜1%<br>进化｜由菊草叶升级（等级 16）</td>
        </tr>
        <tr>
            <td>154</td>
            <td><img src="https://www.serebii.net/pokemon/art/154.png"></td>
            <td>大竺葵</td>
            <td>44号道路｜草地（夜晚）｜Lv.40｜1%<br>进化｜由月桂叶升级（等级 32）</td>
        </tr>
        <tr>
            <td>155</td>
            <td><img src="https://www.serebii.net/pokemon/art/155.png"></td>
            <td>火球鼠</td>
            <td>30号道路｜草地（早晨）｜Lv.4｜10%<br>34号道路｜草地（全天）｜Lv.10｜10%</td>
        </tr>
        <tr>
            <td>156</td>
            <td><img src="https://www.serebii.net/pokemon/art/156.png"></td>
            <td>火岩鼠</td>
            <td>43号道路｜草地（夜晚）｜Lv.24｜1%<br>进化｜由火球鼠升级（等级 14）</td>
        </tr>
        <tr>
            <td>157</td>
            <td><img src="https://www.serebii.net/pokemon/art/157.png"></td>
            <td>火暴兽</td>
            <td>44号道路｜草地（白天）｜Lv.40｜4%<br>进化｜由火岩鼠升级（等级 36）</td>
        </tr>
        <tr>
            <td>158</td>
            <td><img src="https://www.serebii.net/pokemon/art/158.png"></td>
            <td>小锯鳄</td>
            <td>24号道路｜冲浪｜Lv.5–55｜30%<br>30号道路｜草地（早晨）｜Lv.3｜10%<br>32号道路｜草地（全天）｜Lv.5｜10%<br>34号道路｜草地（夜晚）｜Lv.11｜10%</td>
        </tr>
        <tr>
            <td>159</td>
            <td><img src="https://www.serebii.net/pokemon/art/159.png"></td>
            <td>蓝鳄</td>
            <td>22号道路｜冲浪｜Lv.5–50｜30%<br>擂钵山（瀑布上方房间）｜冲浪｜Lv.20–40｜5%<br>漩涡岛 地下1楼｜草地（白天）｜Lv.44｜10%<br>进化｜由小锯鳄升级（等级 18）</td>
        </tr>
        <tr>
            <td>160</td>
            <td><img src="https://www.serebii.net/pokemon/art/160.png"></td>
            <td>大力鳄</td>
            <td>10号道路｜冲浪｜Lv.10–50｜30%<br>21号道路｜冲浪｜Lv.30–50｜30%<br>擂钵山（瀑布房间）｜冲浪｜Lv.15–40｜5%<br>漩涡岛 地下1楼｜草地（夜晚）｜Lv.44｜10%<br>进化｜由蓝鳄升级（等级 30）</td>
        </tr>
        <tr>
            <td>161</td>
            <td><img src="https://www.serebii.net/pokemon/art/161.png"></td>
            <td>尾立</td>
            <td>1号道路｜草地（早晨/白天）｜Lv.53｜10%<br>29号道路｜草地（早晨/白天）｜Lv.3｜20%<br>29号道路｜草地（早晨）｜Lv.2｜10%<br>29号道路｜草地（白天）｜Lv.2｜5%</td>
        </tr>
        <tr>
            <td>162</td>
            <td><img src="https://www.serebii.net/pokemon/art/162.png"></td>
            <td>大尾立</td>
            <td>1号道路｜草地（早晨/白天）｜Lv.56｜5%<br>30号道路｜草地（白天）｜Lv.4｜5%<br>进化｜由尾立升级（等级 15）</td>
        </tr>
        <tr>
            <td>163</td>
            <td><img src="https://www.serebii.net/pokemon/art/163.png"></td>
            <td>咕咕</td>
            <td>1号道路｜草地（夜晚）｜Lv.52｜30%<br>1号道路｜草地（夜晚）｜Lv.53｜10%<br>1号道路｜草地（夜晚）｜Lv.54｜5%<br>29号道路｜草地（夜晚）｜Lv.2｜10%<br>29号道路｜草地（夜晚）｜Lv.4｜5%<br>2号道路（北·常磐森林上方）｜草地（夜晚）｜Lv.50｜30%<br>2号道路（南·常磐森林下方）｜草地（夜晚）｜Lv.51｜30%<br>2号道路（南·常磐森林下方）｜草地（夜晚）｜Lv.55｜20%<br>30号道路｜草地（夜晚）｜Lv.4｜15%<br>31号道路｜草地（夜晚）｜Lv.5｜5%<br>35号道路｜草地（夜晚）｜Lv.16｜4%<br>36号道路｜草地（夜晚）｜Lv.18｜4%<br>常磐森林｜草地（夜晚）｜Lv.50｜20%<br>自然公园｜草地（夜晚）｜Lv.15｜60%<br>自然公园｜草地（夜晚）｜Lv.17｜9%</td>
        </tr>
        <tr>
            <td>164</td>
            <td><img src="https://www.serebii.net/pokemon/art/164.png"></td>
            <td>猫头夜鹰</td>
            <td>13号道路｜草地（夜晚）｜Lv.50｜10%<br>14号道路｜草地（夜晚）｜Lv.55｜10%<br>15号道路｜草地（夜晚）｜Lv.55｜10%<br>2号道路（北·常磐森林上方）｜草地（夜晚）｜Lv.60｜10%<br>2号道路（南·常磐森林下方）｜草地（夜晚）｜Lv.56｜14%<br>30号道路｜草地（夜晚）｜Lv.4｜4%<br>31号道路｜草地（夜晚）｜Lv.5｜4%<br>43号道路｜草地（夜晚）｜Lv.22｜10%<br>47号道路｜草地（夜晚）｜Lv.41｜20%<br>8号道路｜草地（夜晚）｜Lv.47｜20%<br>8号道路｜草地（夜晚）｜Lv.51｜5%<br>常磐森林｜草地（夜晚）｜Lv.60｜10%<br>进化｜由咕咕升级（等级 20）</td>
        </tr>
        <tr>
            <td>165</td>
            <td><img src="https://www.serebii.net/pokemon/art/165.png"></td>
            <td>芭瓢虫</td>
            <td>30号道路｜草地（早晨）｜Lv.2｜10%<br>31号道路｜草地（白天）｜Lv.3｜10%</td>
        </tr>
        <tr>
            <td>166</td>
            <td><img src="https://www.serebii.net/pokemon/art/166.png"></td>
            <td>安瓢虫</td>
            <td>30号道路｜草地（白天）｜Lv.2｜10%<br>进化｜由芭瓢虫升级（等级 18）</td>
        </tr>
        <tr>
            <td>167</td>
            <td><img src="https://www.serebii.net/pokemon/art/167.png"></td>
            <td>圆丝蛛</td>
            <td>2号道路（北·常磐森林上方）｜草地（夜晚）｜Lv.50｜20%<br>2号道路（北·常磐森林上方）｜草地（夜晚）｜Lv.55｜10%<br>2号道路（北·常磐森林上方）｜草地（夜晚）｜Lv.60｜1%<br>2号道路（北·常磐森林上方）｜草地（早晨）｜Lv.60｜4%<br>2号道路（南·常磐森林下方）｜草地（夜晚）｜Lv.51｜20%<br>2号道路（南·常磐森林下方）｜草地（夜晚）｜Lv.55｜10%<br>2号道路（南·常磐森林下方）｜草地（夜晚）｜Lv.56｜1%<br>2号道路（南·常磐森林下方）｜草地（早晨）｜Lv.56｜4%<br>30号道路｜草地（夜晚）｜Lv.2｜30%<br>31号道路｜草地（夜晚）｜Lv.3｜30%<br>37号道路｜草地（夜晚）｜Lv.14｜20%<br>37号道路｜草地（夜晚）｜Lv.20｜8%</td>
        </tr>
        <tr>
            <td>168</td>
            <td><img src="https://www.serebii.net/pokemon/art/168.png"></td>
            <td>阿利多斯</td>
            <td>2号道路（北·常磐森林上方）｜草地（夜晚）｜Lv.60｜5%<br>2号道路（南·常磐森林下方）｜草地（夜晚）｜Lv.56｜5%<br>阿露福遗迹（外部）｜草地（夜晚）｜Lv.30｜10%<br>进化｜由圆丝蛛升级（等级 22）</td>
        </tr>
        <tr>
            <td>169</td>
            <td><img src="https://www.serebii.net/pokemon/art/169.png"></td>
            <td>叉字蝠</td>
            <td>白银山（山腰）｜草地（夜晚）｜Lv.67｜10%<br>进化｜由大嘴蝠亲密度</td>
        </tr>
        <tr>
            <td>170</td>
            <td><img src="https://www.serebii.net/pokemon/art/170.png"></td>
            <td>灯笼鱼</td>
            <td>20号道路｜厉害钓竿｜Lv.40｜40%<br>20号道路｜好钓竿｜Lv.20｜16%<br>21号道路｜厉害钓竿｜Lv.40｜40%<br>21号道路｜好钓竿｜Lv.20｜16%<br>26号道路｜厉害钓竿｜Lv.40｜40%<br>26号道路｜好钓竿｜Lv.20｜16%<br>27号道路｜厉害钓竿｜Lv.40｜40%<br>27号道路｜好钓竿｜Lv.20｜16%<br>41号道路｜厉害钓竿｜Lv.40｜40%<br>41号道路｜好钓竿｜Lv.20｜16%<br>47号道路｜厉害钓竿｜Lv.40｜40%<br>47号道路｜好钓竿｜Lv.20｜16%<br>枯叶市｜厉害钓竿｜Lv.40｜40%<br>枯叶市｜好钓竿｜Lv.20｜16%<br>白银山 1楼｜冲浪｜Lv.35–45｜30%<br>真新镇｜厉害钓竿｜Lv.40｜40%<br>真新镇｜好钓竿｜Lv.20｜16%<br>红莲岛｜厉害钓竿｜Lv.40｜40%<br>红莲岛｜好钓竿｜Lv.20｜16%<br>若叶镇｜厉害钓竿｜Lv.40｜40%</td>
        </tr>
        <tr>
            <td>171</td>
            <td><img src="https://www.serebii.net/pokemon/art/171.png"></td>
            <td>电灯怪</td>
            <td>20号道路｜厉害钓竿｜Lv.40｜4%<br>21号道路｜厉害钓竿｜Lv.40｜4%<br>26号道路｜厉害钓竿｜Lv.40｜4%<br>27号道路｜厉害钓竿｜Lv.40｜4%<br>41号道路｜厉害钓竿｜Lv.40｜4%<br>47号道路｜厉害钓竿｜Lv.40｜4%<br>枯叶市｜厉害钓竿｜Lv.40｜4%<br>白银山（外部·宝可梦中心附近）｜冲浪｜Lv.35–45｜30%<br>真新镇｜厉害钓竿｜Lv.40｜4%<br>红莲岛｜厉害钓竿｜Lv.40｜4%<br>若叶镇｜厉害钓竿｜Lv.40｜4%<br>进化｜由灯笼鱼升级（等级 27）</td>
        </tr>
        <tr>
            <td>172</td>
            <td><img src="https://www.serebii.net/pokemon/art/172.png"></td>
            <td>皮丘</td>
            <td>常磐森林｜草地（白天）｜Lv.55｜10%</td>
        </tr>
        <tr>
            <td>173</td>
            <td><img src="https://www.serebii.net/pokemon/art/173.png"></td>
            <td>皮宝宝*</td>
            <td>2号道路（北·常磐森林上方）｜草地（白天）｜Lv.55｜10%</td>
        </tr>
        <tr>
            <td>174</td>
            <td><img src="https://www.serebii.net/pokemon/art/174.png"></td>
            <td>宝宝丁*</td>
            <td>2号道路（北·常磐森林上方）｜草地（夜晚）｜Lv.55｜10%</td>
        </tr>
        <tr>
            <td>175</td>
            <td><img src="https://www.serebii.net/pokemon/art/175.png"></td>
            <td>波克比*</td>
            <td>2号道路（北·常磐森林上方）｜草地（白天）｜Lv.55｜10%</td>
        </tr>
        <tr>
            <td>176</td>
            <td><img src="https://www.serebii.net/pokemon/art/176.png"></td>
            <td>波克基古*</td>
            <td>24号道路｜草地（夜晚）｜Lv.55｜5%<br>进化｜由波克比*亲密度</td>
        </tr>
        <tr>
            <td>177</td>
            <td><img src="https://www.serebii.net/pokemon/art/177.png"></td>
            <td>天然雀</td>
            <td>22号道路｜草地（夜晚）｜Lv.53｜20%<br>阿露福遗迹（外部）｜草地大量出现｜Lv.27<br>阿露福遗迹（外部）｜草地（夜晚）｜Lv.27｜50%<br>阿露福遗迹（外部）｜草地（早晨/白天）｜Lv.30｜10%<br>阿露福遗迹（外部）｜草地（早晨）｜Lv.27｜80%<br>阿露福遗迹（外部）｜草地（白天）｜Lv.27｜30%</td>
        </tr>
        <tr>
            <td>178</td>
            <td><img src="https://www.serebii.net/pokemon/art/178.png"></td>
            <td>天然鸟</td>
            <td>21号道路｜草地（夜晚）｜Lv.60｜5%<br>进化｜由天然雀升级（等级 25）</td>
        </tr>
        <tr>
            <td>179</td>
            <td><img src="https://www.serebii.net/pokemon/art/179.png"></td>
            <td>咩利羊</td>
            <td>18号道路｜草地（早晨）｜Lv.50｜10%<br>32号道路｜草地（夜晚）｜Lv.10｜10%<br>32号道路｜草地（早晨/白天）｜Lv.6｜10%<br>42号道路｜草地（全天）｜Lv.19｜20%<br>42号道路｜草地（早晨/夜晚）｜Lv.20｜10%<br>43号道路｜草地（全天）｜Lv.24｜5%</td>
        </tr>
        <tr>
            <td>180</td>
            <td><img src="https://www.serebii.net/pokemon/art/180.png"></td>
            <td>茸茸羊</td>
            <td>17号道路｜草地（早晨）｜Lv.50｜10%<br>42号道路｜草地（早晨）｜Lv.24｜10%<br>42号道路｜草地（白天/夜晚）｜Lv.24｜9%<br>43号道路｜草地大量出现｜Lv.21<br>43号道路｜草地（全天）｜Lv.21｜30%<br>43号道路｜草地（白天）｜Lv.24｜2%<br>进化｜由咩利羊升级（等级 15）</td>
        </tr>
        <tr>
            <td>181</td>
            <td><img src="https://www.serebii.net/pokemon/art/181.png"></td>
            <td>电龙</td>
            <td>16号道路｜草地（早晨）｜Lv.47｜10%<br>进化｜由茸茸羊升级（等级 30）</td>
        </tr>
        <tr>
            <td>182</td>
            <td><img src="https://www.serebii.net/pokemon/art/182.png"></td>
            <td>美丽花</td>
            <td>16号道路｜草地（白天）｜Lv.48｜10%<br>进化｜由臭臭花使用道具（日之石）</td>
        </tr>
        <tr>
            <td>183</td>
            <td><img src="https://www.serebii.net/pokemon/art/183.png"></td>
            <td>玛力露*</td>
            <td>16号道路｜草地（白天）｜Lv.46｜10%<br>4号道路｜冲浪｜Lv.5–50｜30%<br>9号道路｜冲浪｜Lv.10–50｜30%<br>擂钵山（瀑布房间）｜草地大量出现｜Lv.20<br>擂钵山（瀑布房间）｜草地（全天）｜Lv.25｜1%<br>进化｜由露力丽*亲密度</td>
        </tr>
        <tr>
            <td>184</td>
            <td><img src="https://www.serebii.net/pokemon/art/184.png"></td>
            <td>玛力露丽*</td>
            <td>15号道路｜草地（白天）｜Lv.54｜1%<br>27号道路｜冲浪｜Lv.15–50｜30%<br>28号道路｜冲浪｜Lv.35–50｜30%<br>进化｜由玛力露*升级（等级 18）</td>
        </tr>
        <tr>
            <td>185</td>
            <td><img src="https://www.serebii.net/pokemon/art/185.png"></td>
            <td>树才怪</td>
            <td>29号道路｜草地（夜晚）｜Lv.3｜10%<br>29号道路｜草地（早晨）｜Lv.2｜20%<br>进化｜由盆才怪升级并学会招式（模仿）</td>
        </tr>
        <tr>
            <td>186</td>
            <td><img src="https://www.serebii.net/pokemon/art/186.png"></td>
            <td>蚊香蛙皇</td>
            <td>26号道路｜冲浪｜Lv.25–35｜30%<br>吉花市｜冲浪｜Lv.15–40｜5%<br>连接洞窟 地下2楼｜草地（白天）｜Lv.28｜10%<br>进化｜由蚊香君升级并学会招式（冲浪）</td>
        </tr>
        <tr>
            <td>187</td>
            <td><img src="https://www.serebii.net/pokemon/art/187.png"></td>
            <td>毽子草</td>
            <td>13号道路｜草地（早晨/白天）｜Lv.52｜9%<br>14号道路｜草地（早晨/白天）｜Lv.54｜4%<br>15号道路｜草地（早晨/白天）｜Lv.52｜5%<br>15号道路｜草地（早晨）｜Lv.54｜9%<br>15号道路｜草地（白天）｜Lv.54｜8%<br>32号道路｜草地（早晨）｜Lv.10｜5%<br>32号道路｜草地（白天）｜Lv.10｜9%<br>33号道路｜草地大量出现｜Lv.9<br>33号道路｜草地（早晨/白天）｜Lv.9｜30%<br>33号道路｜草地（早晨）｜Lv.11｜1%<br>48号道路｜草地（全天）｜Lv.20｜10%<br>48号道路｜草地（早晨）｜Lv.22｜1%</td>
        </tr>
        <tr>
            <td>188</td>
            <td><img src="https://www.serebii.net/pokemon/art/188.png"></td>
            <td>毽子花</td>
            <td>14号道路｜草地（早晨/白天）｜Lv.56｜5%<br>33号道路｜草地（夜晚）｜Lv.9｜10%<br>33号道路｜草地（白天）｜Lv.11｜1%<br>进化｜由毽子草升级（等级 18）</td>
        </tr>
        <tr>
            <td>189</td>
            <td><img src="https://www.serebii.net/pokemon/art/189.png"></td>
            <td>毽子棉</td>
            <td>33号道路｜草地（夜晚）｜Lv.11｜5%<br>进化｜由毽子花升级（等级 27）</td>
        </tr>
        <tr>
            <td>190</td>
            <td><img src="https://www.serebii.net/pokemon/art/190.png"></td>
            <td>长尾怪手</td>
            <td>栎树林｜草地（白天）｜Lv.9｜5%</td>
        </tr>
        <tr>
            <td>191</td>
            <td><img src="https://www.serebii.net/pokemon/art/191.png"></td>
            <td>向日种子</td>
            <td>24号道路｜草地（白天）｜Lv.50｜30%<br>栎树林｜草地（白天）｜Lv.8｜20%<br>自然公园｜草地（白天）｜Lv.15｜10%<br>自然公园｜草地（白天）｜Lv.17｜5%</td>
        </tr>
        <tr>
            <td>192</td>
            <td><img src="https://www.serebii.net/pokemon/art/192.png"></td>
            <td>向日花怪</td>
            <td>栎树林｜草地（夜晚）｜Lv.8｜20%<br>进化｜由向日种子使用道具（日之石）</td>
        </tr>
        <tr>
            <td>193</td>
            <td><img src="https://www.serebii.net/pokemon/art/193.png"></td>
            <td>蜻蜻蜓</td>
            <td>35号道路｜草地大量出现｜Lv.15<br>35号道路｜草地（全天）｜Lv.16｜1%<br>栎树林｜草地（夜晚）｜Lv.8｜10%</td>
        </tr>
        <tr>
            <td>194</td>
            <td><img src="https://www.serebii.net/pokemon/art/194.png"></td>
            <td>乌波</td>
            <td>32号道路｜草地（夜晚）｜Lv.10｜4%<br>32号道路｜草地（夜晚）｜Lv.6｜30%<br>34号道路｜冲浪｜Lv.10–40｜30%<br>断崖之门｜冲浪大量出现｜Lv.30–40<br>断崖之门｜冲浪｜Lv.30–40｜60%<br>断崖洞窟｜草地（早晨/白天）｜Lv.34｜5%<br>玉虹市｜冲浪｜Lv.30–40｜30%<br>连接洞窟 1楼｜冲浪大量出现｜Lv.10–40<br>连接洞窟 1楼｜冲浪｜Lv.10–40｜60%<br>连接洞窟 地下1楼｜冲浪大量出现｜Lv.10–40<br>连接洞窟 地下1楼｜冲浪｜Lv.10–40｜60%<br>阿露福遗迹（外部）｜冲浪大量出现｜Lv.10–40<br>阿露福遗迹（外部）｜冲浪｜Lv.10–40｜60%</td>
        </tr>
        <tr>
            <td>195</td>
            <td><img src="https://www.serebii.net/pokemon/art/195.png"></td>
            <td>沼王</td>
            <td>10号道路｜草地（夜晚）｜Lv.48｜20%<br>10号道路｜草地（夜晚）｜Lv.54｜5%<br>12号道路｜冲浪｜Lv.45–60｜30%<br>13号道路｜冲浪｜Lv.25｜30%<br>13号道路｜草地（夜晚）｜Lv.52｜13%<br>14号道路｜草地（夜晚）｜Lv.54｜5%<br>14号道路｜草地（夜晚）｜Lv.56｜4%<br>15号道路｜草地（夜晚）｜Lv.52｜5%<br>15号道路｜草地（夜晚）｜Lv.54｜4%<br>26号道路｜草地（夜晚）｜Lv.45｜8%<br>27号道路｜草地（夜晚）｜Lv.42｜40%<br>32号道路｜冲浪｜Lv.15–40｜30%<br>断崖之门｜冲浪｜Lv.30–40｜5%<br>断崖洞窟｜草地（早晨/白天）｜Lv.34｜5%<br>栎树林｜冲浪｜Lv.5–40｜30%<br>玉虹市｜冲浪｜Lv.30–40｜5%<br>白银山 3楼｜草地大量出现｜Lv.72<br>白银山 3楼｜草地（全天）｜Lv.72｜20%<br>白银山 3楼｜草地（早晨/白天）｜Lv.76｜10%<br>白银山 4楼｜草地（全天）｜Lv.77｜10%<br>白银山 4楼｜草地（早晨/白天）｜Lv.84｜10%<br>白银山（山顶雪地）｜草地（全天）｜Lv.66｜10%<br>白银山（山顶雪地）｜草地（早晨）｜Lv.71｜5%<br>白银山（火焰鸟房间）｜草地大量出现｜Lv.70<br>白银山（火焰鸟房间）｜草地（全天）｜Lv.70｜30%<br>白银山（火焰鸟房间）｜草地（早晨）｜Lv.75｜10%<br>白银山（达人带房间）｜草地大量出现｜Lv.65<br>白银山（达人带房间）｜草地（全天）｜Lv.73｜5%<br>白银山（达人带房间）｜草地（早晨）｜Lv.65｜30%<br>白银山（达人带房间）｜草地（白天）｜Lv.65｜20%<br>连接洞窟 1楼｜冲浪｜Lv.10–40｜5%<br>连接洞窟 1楼｜冲浪｜Lv.15–40｜30%<br>连接洞窟 地下1楼｜冲浪｜Lv.10–40｜5%<br>连接洞窟 地下1楼｜冲浪｜Lv.15–40｜30%<br>连接洞窟 地下2楼｜冲浪｜Lv.15–40｜30%<br>阿露福遗迹（外部）｜冲浪｜Lv.10–40｜4%<br>进化｜由乌波升级（等级 20）</td>
        </tr>
        <tr>
            <td>196</td>
            <td><img src="https://www.serebii.net/pokemon/art/196.png"></td>
            <td>太阳伊布</td>
            <td>漩涡岛 1楼｜草地（白天）｜Lv.40｜10%<br>进化｜由伊布白天亲密度</td>
        </tr>
        <tr>
            <td>197</td>
            <td><img src="https://www.serebii.net/pokemon/art/197.png"></td>
            <td>月亮伊布</td>
            <td>漩涡岛 1楼｜草地（夜晚）｜Lv.40｜10%<br>进化｜由伊布夜晚亲密度</td>
        </tr>
        <tr>
            <td>198</td>
            <td><img src="https://www.serebii.net/pokemon/art/198.png"></td>
            <td>黑暗鸦</td>
            <td>16号道路｜草地（夜晚）｜Lv.52｜10%<br>45号道路｜草地（夜晚）｜Lv.37｜10%<br>7号道路｜草地（夜晚）｜Lv.47｜30%<br>7号道路｜草地（夜晚）｜Lv.53｜4%</td>
        </tr>
        <tr>
            <td>199</td>
            <td><img src="https://www.serebii.net/pokemon/art/199.png"></td>
            <td>呆呆王</td>
            <td>46号道路｜草地（夜晚）｜Lv.4｜10%<br>枯叶市｜冲浪｜Lv.40–50｜5%<br>进化｜由呆呆兽升级且队伍中有指定宝可梦（大舌贝）</td>
        </tr>
        <tr>
            <td>200</td>
            <td><img src="https://www.serebii.net/pokemon/art/200.png"></td>
            <td>梦妖</td>
            <td>46号道路｜草地（夜晚）｜Lv.4｜20%<br>喇叭芽之塔 3楼｜草地（夜晚）｜Lv.4｜20%<br>断崖洞窟｜草地（夜晚）｜Lv.34｜5%<br>白银山 3楼｜草地（夜晚）｜Lv.76｜10%<br>白银山 4楼｜草地（夜晚）｜Lv.84｜10%<br>白银山（山顶雪地）｜草地（夜晚）｜Lv.68｜10%<br>白银山（山顶雪地）｜草地（夜晚）｜Lv.71｜5%<br>白银山（火焰鸟房间）｜草地（夜晚）｜Lv.75｜10%<br>白银山（达人带房间）｜草地（夜晚）｜Lv.65｜30%<br>铃铛塔 2楼｜草地（夜晚）｜Lv.40｜10%</td>
        </tr>
        <tr>
            <td>201</td>
            <td><img src="https://www.serebii.net/pokemon/art/201.png"></td>
            <td>未知图腾</td>
            <td>阿露福遗迹（内部·主室·备用）｜广播(丰缘之声)｜Lv.5<br>阿露福遗迹（内部·主室·备用）｜广播(神奥之声)｜Lv.5<br>阿露福遗迹（内部·主室·备用）｜草地大量出现｜Lv.5<br>阿露福遗迹（内部·主室·备用）｜草地（全天）｜Lv.5｜200%<br>阿露福遗迹（内部·主室）｜广播(丰缘之声)｜Lv.5<br>阿露福遗迹（内部·主室）｜广播(神奥之声)｜Lv.5<br>阿露福遗迹（内部·主室）｜草地大量出现｜Lv.5<br>阿露福遗迹（内部·主室）｜草地（全天）｜Lv.5｜100%<br>阿露福遗迹（内部·梯子房间）｜广播(丰缘之声)｜Lv.5<br>阿露福遗迹（内部·梯子房间）｜广播(神奥之声)｜Lv.5<br>阿露福遗迹（内部·梯子房间）｜草地大量出现｜Lv.5<br>阿露福遗迹（内部·梯子房间）｜草地（全天）｜Lv.5｜100%</td>
        </tr>
        <tr>
            <td>202</td>
            <td><img src="https://www.serebii.net/pokemon/art/202.png"></td>
            <td>果然翁</td>
            <td>46号道路｜草地（白天）｜Lv.4｜10%<br>华蓝洞窟 1楼｜草地（全天）｜Lv.60｜5%<br>华蓝洞窟 地下1楼｜草地（全天）｜Lv.65｜5%<br>华蓝洞窟 地下2楼｜草地（全天）｜Lv.49｜4%<br>黑暗洞穴（45号道路入口）｜草地（全天）｜Lv.40｜5%<br>黑暗洞穴（45号道路入口）｜草地（全天）｜Lv.45｜5%<br>进化｜由小果然升级（等级 15）</td>
        </tr>
        <tr>
            <td>203</td>
            <td><img src="https://www.serebii.net/pokemon/art/203.png"></td>
            <td>麒麟奇</td>
            <td>43号道路｜草地（全天）｜Lv.21｜20%<br>43号道路｜草地（早晨/白天）｜Lv.22｜10%<br>46号道路｜草地（白天）｜Lv.5｜5%<br>48号道路｜草地（全天）｜Lv.20｜5%</td>
        </tr>
        <tr>
            <td>204</td>
            <td><img src="https://www.serebii.net/pokemon/art/204.png"></td>
            <td>榛果球</td>
            <td>47号道路｜草地（白天）｜Lv.40｜1%</td>
        </tr>
        <tr>
            <td>205</td>
            <td><img src="https://www.serebii.net/pokemon/art/205.png"></td>
            <td>佛烈托斯</td>
            <td>47号道路｜草地（夜晚）｜Lv.40｜1%<br>进化｜由榛果球升级（等级 31）</td>
        </tr>
        <tr>
            <td>206</td>
            <td><img src="https://www.serebii.net/pokemon/art/206.png"></td>
            <td>土龙弟弟</td>
            <td>黑暗洞穴（31号道路入口）｜碎岩｜Lv.4–8｜90%<br>黑暗洞穴（31号道路入口）｜草地大量出现｜Lv.4<br>黑暗洞穴（31号道路入口）｜草地（全天）｜Lv.5｜1%<br>黑暗洞穴（31号道路入口）｜草地（夜晚）｜Lv.4｜10%</td>
        </tr>
        <tr>
            <td>207</td>
            <td><img src="https://www.serebii.net/pokemon/art/207.png"></td>
            <td>天蝎</td>
            <td>45号道路｜草地（夜晚）｜Lv.40｜10%<br>45号道路｜草地（早晨/白天）｜Lv.40｜20%<br>黑暗洞穴（31号道路入口）｜草地（夜晚）｜Lv.4｜10%</td>
        </tr>
        <tr>
            <td>208</td>
            <td><img src="https://www.serebii.net/pokemon/art/208.png"></td>
            <td>大钢蛇</td>
            <td>断崖洞窟｜草地（全天）｜Lv.34｜2%<br>白银山（火焰鸟房间）｜草地（全天）｜Lv.70｜20%<br>黑暗洞穴（31号道路入口）｜草地（夜晚）｜Lv.5｜5%<br>进化｜由大岩蛇升级并学会招式（铁尾）</td>
        </tr>
        <tr>
            <td>209</td>
            <td><img src="https://www.serebii.net/pokemon/art/209.png"></td>
            <td>布鲁*</td>
            <td>38号道路｜草地大量出现｜Lv.18<br>38号道路｜草地（全天）｜Lv.20｜1%<br>44号道路｜草地（白天）｜Lv.35｜10%</td>
        </tr>
        <tr>
            <td>210</td>
            <td><img src="https://www.serebii.net/pokemon/art/210.png"></td>
            <td>布鲁皇*</td>
            <td>44号道路｜草地（夜晚）｜Lv.35｜10%<br>进化｜由布鲁*升级（等级 23）</td>
        </tr>
        <tr>
            <td>211</td>
            <td><img src="https://www.serebii.net/pokemon/art/211.png"></td>
            <td>千针鱼</td>
            <td>12号道路｜厉害钓竿｜Lv.40｜4%<br>13号道路｜厉害钓竿｜Lv.40｜4%<br>32号道路｜厉害钓竿大量出现｜Lv.40<br>32号道路｜厉害钓竿｜Lv.40｜4%<br>32号道路｜好钓竿｜Lv.20｜1%<br>44号道路｜冲浪｜Lv.15–40｜30%<br>华蓝市｜冲浪｜Lv.40–50｜5%</td>
        </tr>
        <tr>
            <td>212</td>
            <td><img src="https://www.serebii.net/pokemon/art/212.png"></td>
            <td>巨钳螳螂</td>
            <td>擂钵山（瀑布上方房间）｜草地（夜晚）｜Lv.39｜10%<br>进化｜由飞天螳螂升级并学会招式（暗袭要害）</td>
        </tr>
        <tr>
            <td>213</td>
            <td><img src="https://www.serebii.net/pokemon/art/213.png"></td>
            <td>壶壶</td>
            <td>擂钵山（瀑布上方房间）｜草地（夜晚）｜Lv.39｜10%<br>枯叶市｜碎岩｜Lv.32–35｜10%<br>湛蓝市｜碎岩｜Lv.23–28｜10%</td>
        </tr>
        <tr>
            <td>214</td>
            <td><img src="https://www.serebii.net/pokemon/art/214.png"></td>
            <td>赫拉克罗斯</td>
            <td>擂钵山（瀑布上方房间）｜草地（白天）｜Lv.39｜10%</td>
        </tr>
        <tr>
            <td>215</td>
            <td><img src="https://www.serebii.net/pokemon/art/215.png"></td>
            <td>狃拉</td>
            <td>28号道路｜草地（夜晚）｜Lv.66｜10%<br>冰雪小径 地下1楼｜草地（白天）｜Lv.37｜10%<br>白银山 3楼｜草地（全天）｜Lv.72｜20%<br>白银山 4楼｜草地大量出现｜Lv.77<br>白银山 4楼｜草地（全天）｜Lv.77｜20%<br>白银山（外部·宝可梦中心附近）｜草地（夜晚）｜Lv.66｜4%<br>白银山（外部·宝可梦中心附近）｜草地（夜晚）｜Lv.69｜5%<br>白银山（山顶雪地）｜草地大量出现｜Lv.66<br>白银山（山顶雪地）｜草地（全天）｜Lv.66｜20%</td>
        </tr>
        <tr>
            <td>216</td>
            <td><img src="https://www.serebii.net/pokemon/art/216.png"></td>
            <td>熊宝宝</td>
            <td>45号道路｜草地（白天）｜Lv.37｜20%</td>
        </tr>
        <tr>
            <td>217</td>
            <td><img src="https://www.serebii.net/pokemon/art/217.png"></td>
            <td>圈圈熊</td>
            <td>46号道路｜草地（白天）｜Lv.5｜1%<br>冠军之路 1楼｜草地（全天）｜Lv.45｜10%<br>冠军之路 1楼｜草地（全天）｜Lv.47｜5%<br>进化｜由熊宝宝升级（等级 30）</td>
        </tr>
        <tr>
            <td>218</td>
            <td><img src="https://www.serebii.net/pokemon/art/218.png"></td>
            <td>熔岩虫</td>
            <td>16号道路｜草地（全天）｜Lv.52｜5%<br>17号道路｜草地（全天）｜Lv.55｜5%<br>17号道路｜草地（白天）｜Lv.50｜30%<br>18号道路｜草地（全天）｜Lv.55｜5%<br>46号道路｜草地（夜晚）｜Lv.4｜10%</td>
        </tr>
        <tr>
            <td>219</td>
            <td><img src="https://www.serebii.net/pokemon/art/219.png"></td>
            <td>熔岩蜗牛</td>
            <td>46号道路｜草地（夜晚）｜Lv.5｜1%<br>进化｜由熔岩虫升级（等级 38）</td>
        </tr>
        <tr>
            <td>220</td>
            <td><img src="https://www.serebii.net/pokemon/art/220.png"></td>
            <td>小山猪</td>
            <td>冰雪小径 1楼｜草地大量出现｜Lv.37<br>冰雪小径 1楼｜草地（全天）｜Lv.37｜20%<br>冰雪小径 1楼｜草地（早晨/白天）｜Lv.42｜5%<br>冰雪小径 地下1楼｜草地大量出现｜Lv.37<br>冰雪小径 地下1楼｜草地（夜晚）｜Lv.42｜5%<br>冰雪小径 地下1楼｜草地（早晨/白天）｜Lv.42｜10%<br>冰雪小径 地下1楼｜草地（早晨）｜Lv.37｜30%<br>冰雪小径 地下1楼｜草地（白天/夜晚）｜Lv.37｜20%<br>冰雪小径 地下2楼｜草地大量出现｜Lv.37<br>冰雪小径 地下2楼｜草地（全天）｜Lv.37｜20%<br>冰雪小径 地下2楼｜草地（早晨/白天）｜Lv.42｜5%<br>冰雪小径 地下3楼｜草地大量出现｜Lv.40<br>冰雪小径 地下3楼｜草地（夜晚）｜Lv.40｜20%<br>冰雪小径 地下3楼｜草地（早晨/白天）｜Lv.40｜30%<br>冰雪小径 地下3楼｜草地（早晨）｜Lv.42｜10%</td>
        </tr>
        <tr>
            <td>221</td>
            <td><img src="https://www.serebii.net/pokemon/art/221.png"></td>
            <td>长毛猪</td>
            <td>冰雪小径 1楼｜草地（夜晚）｜Lv.40｜10%<br>进化｜由小山猪升级（等级 33）</td>
        </tr>
        <tr>
            <td>222</td>
            <td><img src="https://www.serebii.net/pokemon/art/222.png"></td>
            <td>太阳珊瑚</td>
            <td>19号道路｜厉害钓竿｜Lv.40｜40%<br>19号道路｜好钓竿｜Lv.20｜4%<br>34号道路｜厉害钓竿｜Lv.40｜40%<br>34号道路｜好钓竿｜Lv.20｜4%<br>40号道路｜厉害钓竿｜Lv.40｜40%<br>40号道路｜好钓竿｜Lv.20｜4%<br>43号道路｜草地（夜晚）｜Lv.22｜10%<br>吉花市｜厉害钓竿｜Lv.40｜40%<br>常磐市｜冲浪｜Lv.45–60｜5%<br>浅葱市｜厉害钓竿｜Lv.40｜40%<br>浅葱市｜好钓竿｜Lv.20｜4%<br>湛蓝市｜厉害钓竿｜Lv.40｜40%<br>湛蓝市｜好钓竿｜Lv.20｜4%<br>连接洞窟 地下2楼｜厉害钓竿｜Lv.40｜40%<br>连接洞窟 地下2楼｜好钓竿｜Lv.20｜4%</td>
        </tr>
        <tr>
            <td>223</td>
            <td><img src="https://www.serebii.net/pokemon/art/223.png"></td>
            <td>铁炮鱼</td>
            <td>43号道路｜冲浪｜Lv.10–40｜30%<br>44号道路｜厉害钓竿大量出现｜Lv.40<br>44号道路｜厉害钓竿｜Lv.40｜4%<br>44号道路｜好钓竿｜Lv.20｜1%<br>常磐市｜冲浪｜Lv.45–60｜30%</td>
        </tr>
        <tr>
            <td>224</td>
            <td><img src="https://www.serebii.net/pokemon/art/224.png"></td>
            <td>章鱼桶</td>
            <td>43号道路｜冲浪｜Lv.50｜1%<br>43号道路｜冲浪｜Lv.5–40｜4%<br>真新镇｜冲浪｜Lv.45–55｜30%<br>进化｜由铁炮鱼升级（等级 25）</td>
        </tr>
        <tr>
            <td>225</td>
            <td><img src="https://www.serebii.net/pokemon/art/225.png"></td>
            <td>信使鸟</td>
            <td>冰雪小径 1楼｜草地（全天）｜Lv.37｜10%<br>冰雪小径 1楼｜草地（全天）｜Lv.40｜10%<br>冰雪小径 地下1楼｜草地（全天）｜Lv.40｜20%<br>冰雪小径 地下2楼｜草地（全天）｜Lv.37｜10%<br>冰雪小径 地下2楼｜草地（全天）｜Lv.40｜10%<br>冰雪小径 地下3楼｜草地（全天）｜Lv.40｜20%</td>
        </tr>
        <tr>
            <td>226</td>
            <td><img src="https://www.serebii.net/pokemon/art/226.png"></td>
            <td>巨翅飞鱼</td>
            <td>20号道路｜冲浪｜Lv.50–60｜30%<br>41号道路｜冲浪｜Lv.30–35｜10%<br>擂钵山 地下1楼｜冲浪｜Lv.15–40｜5%<br>进化｜由小球飞鱼升级且队伍中有指定宝可梦（铁炮鱼）</td>
        </tr>
        <tr>
            <td>227</td>
            <td><img src="https://www.serebii.net/pokemon/art/227.png"></td>
            <td>盔甲鸟</td>
            <td>45号道路｜草地（全天）｜Lv.42｜5%<br>擂钵山（瀑布上方房间）｜草地（夜晚）｜Lv.39｜10%</td>
        </tr>
        <tr>
            <td>228</td>
            <td><img src="https://www.serebii.net/pokemon/art/228.png"></td>
            <td>戴鲁比</td>
            <td>29号道路｜草地（白天）｜Lv.3｜10%<br>7号道路｜草地（夜晚）｜Lv.53｜5%</td>
        </tr>
        <tr>
            <td>229</td>
            <td><img src="https://www.serebii.net/pokemon/art/229.png"></td>
            <td>黑鲁加</td>
            <td>擂钵山（瀑布上方房间）｜草地（白天）｜Lv.43｜5%<br>进化｜由戴鲁比升级（等级 24）</td>
        </tr>
        <tr>
            <td>230</td>
            <td><img src="https://www.serebii.net/pokemon/art/230.png"></td>
            <td>刺龙王</td>
            <td>擂钵山（瀑布上方房间）｜冲浪｜Lv.20–40｜30%<br>烟墨市｜冲浪｜Lv.2–45｜4%<br>进化｜由海刺龙升级并学会招式（水炮）</td>
        </tr>
        <tr>
            <td>231</td>
            <td><img src="https://www.serebii.net/pokemon/art/231.png"></td>
            <td>小小象</td>
            <td>45号道路｜草地（全天）｜Lv.42｜10%<br>擂钵山 地下1楼｜草地（白天）｜Lv.18｜10%<br>擂钵山（瀑布上方房间）｜草地（早晨）｜Lv.39｜10%<br>白银山 1楼｜草地（全天）｜Lv.65｜10%<br>白银山 3楼｜草地（全天）｜Lv.72｜10%<br>白银山（山腰）｜草地（全天）｜Lv.68｜10%<br>白银山（达人带房间）｜草地（全天）｜Lv.66｜10%</td>
        </tr>
        <tr>
            <td>232</td>
            <td><img src="https://www.serebii.net/pokemon/art/232.png"></td>
            <td>顿甲</td>
            <td>28号道路｜草地（早晨）｜Lv.60｜20%<br>28号道路｜草地（白天/夜晚）｜Lv.60｜10%<br>冠军之路 1楼｜草地（全天）｜Lv.45｜10%<br>冠军之路 1楼｜草地（早晨/夜晚）｜Lv.47｜5%<br>冠军之路 2楼｜草地（早晨/夜晚）｜Lv.45｜20%<br>冠军之路 2楼｜草地（白天）｜Lv.45｜10%<br>冠军之路 3楼｜草地（夜晚）｜Lv.45｜10%<br>冠军之路 3楼｜草地（早晨/白天）｜Lv.45｜20%<br>擂钵山 地下1楼｜草地（白天）｜Lv.20｜10%<br>白银山 1楼｜草地（早晨）｜Lv.65｜30%<br>白银山 1楼｜草地（白天/夜晚）｜Lv.65｜20%<br>白银山 3楼｜草地（早晨）｜Lv.75｜20%<br>白银山 3楼｜草地（白天/夜晚）｜Lv.75｜10%<br>白银山 4楼｜草地（早晨）｜Lv.80｜20%<br>白银山 4楼｜草地（白天/夜晚）｜Lv.80｜10%<br>白银山（外部·宝可梦中心附近）｜草地（早晨）｜Lv.65｜20%<br>白银山（外部·宝可梦中心附近）｜草地（白天/夜晚）｜Lv.65｜10%<br>白银山（山腰）｜草地（夜晚）｜Lv.72｜5%<br>白银山（山腰）｜草地（早晨/白天）｜Lv.72｜10%<br>白银山（山顶雪地）｜草地（早晨）｜Lv.66｜20%<br>白银山（山顶雪地）｜草地（白天/夜晚）｜Lv.66｜10%<br>白银山（火焰鸟房间）｜草地（早晨）｜Lv.74｜20%<br>白银山（火焰鸟房间）｜草地（白天/夜晚）｜Lv.74｜10%<br>白银山（达人带房间）｜草地（全天）｜Lv.68｜10%<br>白银山（达人带房间）｜草地（早晨）｜Lv.67｜10%<br>进化｜由小小象升级（等级 25）</td>
        </tr>
        <tr>
            <td>233</td>
            <td><img src="https://www.serebii.net/pokemon/art/233.png"></td>
            <td>多边兽Ⅱ</td>
            <td>擂钵山（中央房间）｜草地（白天）｜Lv.20｜10%<br>进化｜由多边兽升级并学会招式（自我再生）</td>
        </tr>
        <tr>
            <td>234</td>
            <td><img src="https://www.serebii.net/pokemon/art/234.png"></td>
            <td>惊角鹿</td>
            <td>36号道路｜草地（全天）｜Lv.18｜5%<br>37号道路｜草地（全天）｜Lv.14｜20%<br>37号道路｜草地（全天）｜Lv.15｜10%<br>45号道路｜草地（夜晚）｜Lv.37｜20%</td>
        </tr>
        <tr>
            <td>235</td>
            <td><img src="https://www.serebii.net/pokemon/art/235.png"></td>
            <td>图图犬</td>
            <td>45号道路｜草地（白天）｜Lv.37｜10%<br>阿露福遗迹（外部）｜草地（全天）｜Lv.30｜10%</td>
        </tr>
        <tr>
            <td>236</td>
            <td><img src="https://www.serebii.net/pokemon/art/236.png"></td>
            <td>无畏小子</td>
            <td>46号道路｜草地（白天）｜Lv.4｜10%</td>
        </tr>
        <tr>
            <td>237</td>
            <td><img src="https://www.serebii.net/pokemon/art/237.png"></td>
            <td>战舞郎</td>
            <td>46号道路｜草地（白天）｜Lv.5｜1%<br>进化｜由无畏小子升级（攻击等于防御）（等级 20）</td>
        </tr>
        <tr>
            <td>238</td>
            <td><img src="https://www.serebii.net/pokemon/art/238.png"></td>
            <td>迷唇娃</td>
            <td>黑暗洞穴（31号道路入口）｜草地（夜晚）｜Lv.5｜4%<br>黑暗洞穴（31号道路入口）｜草地（白天）｜Lv.4｜10%</td>
        </tr>
        <tr>
            <td>239</td>
            <td><img src="https://www.serebii.net/pokemon/art/239.png"></td>
            <td>电击怪</td>
            <td>黑暗洞穴（31号道路入口）｜草地（夜晚）｜Lv.5｜5%</td>
        </tr>
        <tr>
            <td>240</td>
            <td><img src="https://www.serebii.net/pokemon/art/240.png"></td>
            <td>鸭嘴宝宝</td>
            <td>黑暗洞穴（31号道路入口）｜草地（夜晚）｜Lv.5｜5%</td>
        </tr>
        <tr>
            <td>241</td>
            <td><img src="https://www.serebii.net/pokemon/art/241.png"></td>
            <td>大奶罐</td>
            <td>38号道路｜草地（全天）｜Lv.20｜5%<br>39号道路｜草地（全天）｜Lv.20｜5%<br>46号道路｜草地（夜晚）｜Lv.5｜5%<br>47号道路｜草地（全天）｜Lv.41｜20%</td>
        </tr>
        <tr>
            <td>242</td>
            <td><img src="https://www.serebii.net/pokemon/art/242.png"></td>
            <td>幸福蛋</td>
            <td>46号道路｜草地（白天）｜Lv.4｜10%<br>进化｜由吉利蛋亲密度</td>
        </tr>
        <tr>
            <td>243</td>
            <td><img src="https://www.serebii.net/pokemon/art/243.png"></td>
            <td>雷公</td>
            <td>自然公园｜草地（夜晚）｜Lv.17｜1%</td>
        </tr>
        <tr>
            <td>244</td>
            <td><img src="https://www.serebii.net/pokemon/art/244.png"></td>
            <td>炎帝</td>
            <td>自然公园｜草地（夜晚）｜Lv.17｜1%</td>
        </tr>
        <tr>
            <td>245</td>
            <td><img src="https://www.serebii.net/pokemon/art/245.png"></td>
            <td>水君</td>
            <td>真新镇｜冲浪｜Lv.45–55｜1%<br>自然公园｜草地（夜晚）｜Lv.17｜4%</td>
        </tr>
        <tr>
            <td>246</td>
            <td><img src="https://www.serebii.net/pokemon/art/246.png"></td>
            <td>幼基拉斯</td>
            <td>29号道路｜草地（夜晚）｜Lv.2｜20%<br>31号道路｜草地（早晨）｜Lv.3｜10%<br>白银山 1楼｜草地（全天）｜Lv.70｜5%<br>白银山 3楼｜草地（全天）｜Lv.76｜5%<br>白银山 4楼｜草地（全天）｜Lv.84｜5%<br>白银山（山腰）｜草地（全天）｜Lv.72｜5%<br>白银山（山顶雪地）｜草地（全天）｜Lv.71｜10%<br>白银山（火焰鸟房间）｜草地（全天）｜Lv.75｜5%<br>白银山（达人带房间）｜草地（全天）｜Lv.73｜5%</td>
        </tr>
        <tr>
            <td>247</td>
            <td><img src="https://www.serebii.net/pokemon/art/247.png"></td>
            <td>沙基拉斯</td>
            <td>白银山（达人带房间）｜草地（全天）｜Lv.73｜5%<br>自然公园｜草地（夜晚）｜Lv.15｜10%<br>自然公园｜草地（夜晚）｜Lv.17｜5%<br>进化｜由幼基拉斯升级（等级 30）</td>
        </tr>
        <tr>
            <td>248</td>
            <td><img src="https://www.serebii.net/pokemon/art/248.png"></td>
            <td>班基拉斯</td>
            <td>白银山 4楼｜草地（夜晚）｜Lv.84｜1%<br>进化｜由沙基拉斯升级（等级 55）</td>
        </tr>
        <tr>
            <td>249</td>
            <td><img src="https://www.serebii.net/pokemon/art/249.png"></td>
            <td>洛奇亚</td>
            <td>20号道路｜冲浪｜Lv.50–60｜1%<br>48号道路｜草地（夜晚）｜Lv.22｜1%</td>
        </tr>
        <tr>
            <td>250</td>
            <td><img src="https://www.serebii.net/pokemon/art/250.png"></td>
            <td>凤王</td>
            <td>48号道路｜草地（白天）｜Lv.22｜1%</td>
        </tr>
        <tr>
            <td>251</td>
            <td><img src="https://www.serebii.net/pokemon/art/251.png"></td>
            <td>时拉比</td>
            <td>48号道路｜草地（白天/夜晚）｜Lv.22｜4%<br>栎树林｜草地（全天）｜Lv.9｜1%</td>
        </tr>
        <tr>
            <td>252</td>
            <td><img src="https://www.serebii.net/pokemon/art/252.png"></td>
            <td>木守宫</td>
            <td>31号道路｜草地（早晨）｜Lv.4｜10%<br>常磐森林｜草地（夜晚）｜Lv.55｜10%<br>自然公园｜草地（全天）｜Lv.15｜10%</td>
        </tr>
        <tr>
            <td>253</td>
            <td><img src="https://www.serebii.net/pokemon/art/253.png"></td>
            <td>森林蜥蜴</td>
            <td>25号道路｜草地（夜晚）｜Lv.55｜1%<br>进化｜由木守宫升级（等级 16）</td>
        </tr>
        <tr>
            <td>254</td>
            <td><img src="https://www.serebii.net/pokemon/art/254.png"></td>
            <td>蜥蜴王</td>
            <td>24号道路｜草地（白天）｜Lv.55｜1%<br>进化｜由森林蜥蜴升级（等级 36）</td>
        </tr>
        <tr>
            <td>255</td>
            <td><img src="https://www.serebii.net/pokemon/art/255.png"></td>
            <td>火稚鸡</td>
            <td>24号道路｜草地（白天）｜Lv.50｜10%<br>31号道路｜草地（早晨）｜Lv.3｜10%<br>烧焦塔 地下1楼｜草地（全天）｜Lv.19｜10%</td>
        </tr>
        <tr>
            <td>256</td>
            <td><img src="https://www.serebii.net/pokemon/art/256.png"></td>
            <td>力壮鸡</td>
            <td>22号道路｜草地（夜晚）｜Lv.55｜10%<br>进化｜由火稚鸡升级（等级 16）</td>
        </tr>
        <tr>
            <td>257</td>
            <td><img src="https://www.serebii.net/pokemon/art/257.png"></td>
            <td>火焰鸡</td>
            <td>21号道路｜草地（夜晚）｜Lv.60｜4%<br>进化｜由力壮鸡升级（等级 36）</td>
        </tr>
        <tr>
            <td>258</td>
            <td><img src="https://www.serebii.net/pokemon/art/258.png"></td>
            <td>水跃鱼</td>
            <td>19号道路｜冲浪｜Lv.45–55｜30%<br>21号道路｜草地（夜晚）｜Lv.55｜20%<br>31号道路｜草地（早晨）｜Lv.5｜5%<br>擂钵山（瀑布房间）｜草地（全天）｜Lv.20｜10%</td>
        </tr>
        <tr>
            <td>259</td>
            <td><img src="https://www.serebii.net/pokemon/art/259.png"></td>
            <td>沼跃鱼</td>
            <td>12号道路｜冲浪｜Lv.45–60｜5%<br>18号道路｜草地（夜晚）｜Lv.55｜5%<br>进化｜由水跃鱼升级（等级 16）</td>
        </tr>
        <tr>
            <td>260</td>
            <td><img src="https://www.serebii.net/pokemon/art/260.png"></td>
            <td>巨沼怪</td>
            <td>17号道路｜草地（夜晚）｜Lv.55｜1%<br>狩猎地带（占位·未使用）｜冲浪｜Lv.10–45｜5%<br>进化｜由沼跃鱼升级（等级 36）</td>
        </tr>
        <tr>
            <td>261</td>
            <td><img src="https://www.serebii.net/pokemon/art/261.png"></td>
            <td>土狼犬</td>
            <td>17号道路｜草地（白天）｜Lv.50｜10%<br>1号道路｜草地大量出现｜Lv.52</td>
        </tr>
        <tr>
            <td>262</td>
            <td><img src="https://www.serebii.net/pokemon/art/262.png"></td>
            <td>大狼犬</td>
            <td>16号道路｜草地（白天）｜Lv.47｜10%<br>进化｜由土狼犬升级（等级 18）</td>
        </tr>
        <tr>
            <td>263</td>
            <td><img src="https://www.serebii.net/pokemon/art/263.png"></td>
            <td>蛇纹熊</td>
            <td>15号道路｜草地（夜晚）｜Lv.53｜20%<br>喇叭芽之塔 2楼｜广播(丰缘之声)｜Lv.3<br>喇叭芽之塔 3楼｜广播(丰缘之声)｜Lv.3<br>烧焦塔 1楼｜广播(丰缘之声)｜Lv.20<br>烧焦塔 地下1楼｜广播(丰缘之声)｜Lv.100<br>铃铛塔 10楼｜广播(丰缘之声)｜Lv.44<br>铃铛塔 2楼｜广播(丰缘之声)｜Lv.40<br>铃铛塔 3楼｜广播(丰缘之声)｜Lv.40<br>铃铛塔 4楼｜广播(丰缘之声)｜Lv.40<br>铃铛塔 5楼｜广播(丰缘之声)｜Lv.40<br>铃铛塔 6楼｜广播(丰缘之声)｜Lv.40<br>铃铛塔 7楼｜广播(丰缘之声)｜Lv.40<br>铃铛塔 8楼｜广播(丰缘之声)｜Lv.40<br>铃铛塔 9楼｜广播(丰缘之声)｜Lv.42</td>
        </tr>
        <tr>
            <td>264</td>
            <td><img src="https://www.serebii.net/pokemon/art/264.png"></td>
            <td>直冲熊</td>
            <td>10号道路｜广播(丰缘之声)｜Lv.48<br>13号道路｜广播(丰缘之声)｜Lv.50<br>14号道路｜草地（夜晚）｜Lv.53｜10%<br>21号道路｜广播(丰缘之声)｜Lv.50<br>22号道路｜广播(丰缘之声)｜Lv.53<br>24号道路｜广播(丰缘之声)｜Lv.50<br>25号道路｜广播(丰缘之声)｜Lv.50<br>26号道路｜广播(丰缘之声)｜Lv.42<br>27号道路｜广播(丰缘之声)｜Lv.42<br>28号道路｜广播(丰缘之声)｜Lv.61<br>30号道路｜广播(丰缘之声)｜Lv.2<br>32号道路｜广播(丰缘之声)｜Lv.6<br>34号道路｜广播(丰缘之声)｜Lv.10<br>35号道路｜广播(丰缘之声)｜Lv.15<br>42号道路｜广播(丰缘之声)｜Lv.19<br>43号道路｜广播(丰缘之声)｜Lv.21<br>44号道路｜广播(丰缘之声)｜Lv.34<br>45号道路｜广播(丰缘之声)｜Lv.37<br>47号道路｜广播(丰缘之声)｜Lv.41<br>4号道路｜广播(丰缘之声)｜Lv.50<br>6号道路｜广播(丰缘之声)｜Lv.43<br>9号道路｜广播(丰缘之声)｜Lv.49<br>白银山（外部·宝可梦中心附近）｜广播(丰缘之声)｜Lv.64<br>阿露福遗迹（外部）｜广播(丰缘之声)｜Lv.27<br>进化｜由蛇纹熊升级（等级 20）</td>
        </tr>
        <tr>
            <td>265</td>
            <td><img src="https://www.serebii.net/pokemon/art/265.png"></td>
            <td>刺尾虫</td>
            <td>13号道路｜草地（白天）｜Lv.50｜20%</td>
        </tr>
        <tr>
            <td>266</td>
            <td><img src="https://www.serebii.net/pokemon/art/266.png"></td>
            <td>甲壳茧</td>
            <td>13号道路｜草地（夜晚）｜Lv.50｜10%<br>进化｜由刺尾虫升级（个性值条件一）（等级 7）</td>
        </tr>
        <tr>
            <td>267</td>
            <td><img src="https://www.serebii.net/pokemon/art/267.png"></td>
            <td>狩猎凤蝶</td>
            <td>14号道路｜草地（白天）｜Lv.53｜10%<br>进化｜由甲壳茧升级（等级 10）</td>
        </tr>
        <tr>
            <td>268</td>
            <td><img src="https://www.serebii.net/pokemon/art/268.png"></td>
            <td>盾甲茧</td>
            <td>13号道路｜草地（夜晚）｜Lv.50｜20%<br>进化｜由刺尾虫升级（个性值条件二）（等级 7）</td>
        </tr>
        <tr>
            <td>269</td>
            <td><img src="https://www.serebii.net/pokemon/art/269.png"></td>
            <td>毒粉蛾</td>
            <td>14号道路｜草地（白天）｜Lv.53｜10%<br>进化｜由盾甲茧升级（等级 10）</td>
        </tr>
        <tr>
            <td>270</td>
            <td><img src="https://www.serebii.net/pokemon/art/270.png"></td>
            <td>莲叶童子</td>
            <td>11号道路｜草地（夜晚）｜Lv.46｜10%<br>33号道路｜草地（全天）｜Lv.11｜9%<br>狩猎地带（占位·未使用）｜冲浪｜Lv.10–45｜30%</td>
        </tr>
        <tr>
            <td>271</td>
            <td><img src="https://www.serebii.net/pokemon/art/271.png"></td>
            <td>莲帽小童</td>
            <td>11号道路｜草地（夜晚）｜Lv.51｜1%<br>白银山（山顶雪地）｜冲浪｜Lv.30–40｜5%<br>进化｜由莲叶童子升级（等级 14）</td>
        </tr>
        <tr>
            <td>272</td>
            <td><img src="https://www.serebii.net/pokemon/art/272.png"></td>
            <td>乐天河童</td>
            <td>11号道路｜草地（白天）｜Lv.51｜1%<br>白银山（山顶雪地）｜冲浪｜Lv.30–40｜1%<br>进化｜由莲帽小童使用道具（水之石）</td>
        </tr>
        <tr>
            <td>273</td>
            <td><img src="https://www.serebii.net/pokemon/art/273.png"></td>
            <td>橡实果</td>
            <td>11号道路｜草地（白天）｜Lv.46｜10%</td>
        </tr>
        <tr>
            <td>274</td>
            <td><img src="https://www.serebii.net/pokemon/art/274.png"></td>
            <td>长鼻叶</td>
            <td>10号道路｜草地（白天）｜Lv.54｜1%<br>进化｜由橡实果升级（等级 14）</td>
        </tr>
        <tr>
            <td>275</td>
            <td><img src="https://www.serebii.net/pokemon/art/275.png"></td>
            <td>狡猾天狗</td>
            <td>10号道路｜草地（夜晚）｜Lv.54｜4%<br>进化｜由长鼻叶使用道具（叶之石）</td>
        </tr>
        <tr>
            <td>276</td>
            <td><img src="https://www.serebii.net/pokemon/art/276.png"></td>
            <td>傲骨燕</td>
            <td>10号道路｜草地（夜晚）｜Lv.46｜10%</td>
        </tr>
        <tr>
            <td>277</td>
            <td><img src="https://www.serebii.net/pokemon/art/277.png"></td>
            <td>大王燕</td>
            <td>9号道路｜草地（夜晚）｜Lv.49｜10%<br>进化｜由傲骨燕升级（等级 22）</td>
        </tr>
        <tr>
            <td>278</td>
            <td><img src="https://www.serebii.net/pokemon/art/278.png"></td>
            <td>长翅鸥</td>
            <td>9号道路｜草地（白天）｜Lv.49｜10%<br>枯叶市｜冲浪大量出现｜Lv.40–50</td>
        </tr>
        <tr>
            <td>279</td>
            <td><img src="https://www.serebii.net/pokemon/art/279.png"></td>
            <td>大嘴鸥</td>
            <td>9号道路｜草地（夜晚）｜Lv.49｜10%<br>进化｜由长翅鸥升级（等级 25）</td>
        </tr>
        <tr>
            <td>280</td>
            <td><img src="https://www.serebii.net/pokemon/art/280.png"></td>
            <td>拉鲁拉丝*</td>
            <td>34号道路｜草地大量出现｜Lv.10<br>7号道路｜草地（夜晚）｜Lv.47｜10%</td>
        </tr>
        <tr>
            <td>281</td>
            <td><img src="https://www.serebii.net/pokemon/art/281.png"></td>
            <td>奇鲁莉安*</td>
            <td>7号道路｜草地（白天）｜Lv.47｜10%<br>进化｜由拉鲁拉丝*升级（等级 20）</td>
        </tr>
        <tr>
            <td>282</td>
            <td><img src="https://www.serebii.net/pokemon/art/282.png"></td>
            <td>沙奈朵*</td>
            <td>7号道路｜草地（白天/夜晚）｜Lv.53｜1%<br>进化｜由奇鲁莉安*升级（等级 30）</td>
        </tr>
        <tr>
            <td>283</td>
            <td><img src="https://www.serebii.net/pokemon/art/283.png"></td>
            <td>溜溜糖球</td>
            <td>浅红市｜冲浪｜Lv.40–55｜30%<br>红莲岛｜冲浪｜Lv.40–55｜5%</td>
        </tr>
        <tr>
            <td>284</td>
            <td><img src="https://www.serebii.net/pokemon/art/284.png"></td>
            <td>雨翅蛾</td>
            <td>浅红市｜冲浪｜Lv.40–55｜5%<br>红莲岛｜冲浪｜Lv.40–55｜30%<br>进化｜由溜溜糖球升级（等级 22）</td>
        </tr>
        <tr>
            <td>285</td>
            <td><img src="https://www.serebii.net/pokemon/art/285.png"></td>
            <td>蘑蘑菇</td>
            <td>48号道路｜草地（夜晚）｜Lv.24｜10%</td>
        </tr>
        <tr>
            <td>286</td>
            <td><img src="https://www.serebii.net/pokemon/art/286.png"></td>
            <td>斗笠菇</td>
            <td>26号道路｜草地（夜晚）｜Lv.45｜5%<br>进化｜由蘑蘑菇升级（等级 23）</td>
        </tr>
        <tr>
            <td>287</td>
            <td><img src="https://www.serebii.net/pokemon/art/287.png"></td>
            <td>懒人獭</td>
            <td>26号道路｜草地（白天）｜Lv.42｜10%</td>
        </tr>
        <tr>
            <td>288</td>
            <td><img src="https://www.serebii.net/pokemon/art/288.png"></td>
            <td>过动猿</td>
            <td>26号道路｜草地（夜晚）｜Lv.42｜10%<br>进化｜由懒人獭升级（等级 18）</td>
        </tr>
        <tr>
            <td>289</td>
            <td><img src="https://www.serebii.net/pokemon/art/289.png"></td>
            <td>请假王</td>
            <td>26号道路｜草地（白天/夜晚）｜Lv.45｜1%<br>进化｜由过动猿升级（等级 36）</td>
        </tr>
        <tr>
            <td>290</td>
            <td><img src="https://www.serebii.net/pokemon/art/290.png"></td>
            <td>土居忍士</td>
            <td>26号道路｜草地（白天）｜Lv.42｜20%</td>
        </tr>
        <tr>
            <td>291</td>
            <td><img src="https://www.serebii.net/pokemon/art/291.png"></td>
            <td>铁面忍者</td>
            <td>26号道路｜草地（白天）｜Lv.42｜10%<br>进化｜由土居忍士升级（铁面忍者）（等级 20）</td>
        </tr>
        <tr>
            <td>292</td>
            <td><img src="https://www.serebii.net/pokemon/art/292.png"></td>
            <td>脱壳忍者</td>
            <td>26号道路｜草地（夜晚）｜Lv.42｜10%<br>铃铛塔 3楼｜草地（夜晚）｜Lv.40｜20%<br>进化｜由土居忍士升级（脱壳忍者）（等级 20）</td>
        </tr>
        <tr>
            <td>293</td>
            <td><img src="https://www.serebii.net/pokemon/art/293.png"></td>
            <td>咕妞妞</td>
            <td>10号道路｜广播(丰缘之声)｜Lv.48<br>13号道路｜广播(丰缘之声)｜Lv.50<br>21号道路｜广播(丰缘之声)｜Lv.50<br>22号道路｜广播(丰缘之声)｜Lv.53<br>24号道路｜广播(丰缘之声)｜Lv.50<br>25号道路｜广播(丰缘之声)｜Lv.50<br>26号道路｜广播(丰缘之声)｜Lv.42<br>27号道路｜广播(丰缘之声)｜Lv.42<br>28号道路｜广播(丰缘之声)｜Lv.61<br>30号道路｜广播(丰缘之声)｜Lv.2<br>32号道路｜广播(丰缘之声)｜Lv.6<br>34号道路｜广播(丰缘之声)｜Lv.10<br>35号道路｜广播(丰缘之声)｜Lv.15<br>42号道路｜广播(丰缘之声)｜Lv.19<br>43号道路｜广播(丰缘之声)｜Lv.21<br>44号道路｜广播(丰缘之声)｜Lv.34<br>45号道路｜广播(丰缘之声)｜Lv.37<br>47号道路｜广播(丰缘之声)｜Lv.41<br>4号道路｜广播(丰缘之声)｜Lv.50<br>6号道路｜广播(丰缘之声)｜Lv.43<br>9号道路｜广播(丰缘之声)｜Lv.49<br>白银山（外部·宝可梦中心附近）｜广播(丰缘之声)｜Lv.64<br>白银山（山顶雪地）｜草地（白天）｜Lv.66｜10%<br>阿露福遗迹（外部）｜广播(丰缘之声)｜Lv.27</td>
        </tr>
        <tr>
            <td>294</td>
            <td><img src="https://www.serebii.net/pokemon/art/294.png"></td>
            <td>吼爆弹</td>
            <td>白银山（山顶雪地）｜草地（白天）｜Lv.68｜10%<br>进化｜由咕妞妞升级（等级 20）</td>
        </tr>
        <tr>
            <td>295</td>
            <td><img src="https://www.serebii.net/pokemon/art/295.png"></td>
            <td>爆音怪</td>
            <td>白银山（山顶雪地）｜草地（白天）｜Lv.71｜5%<br>进化｜由吼爆弹升级（等级 40）</td>
        </tr>
        <tr>
            <td>296</td>
            <td><img src="https://www.serebii.net/pokemon/art/296.png"></td>
            <td>幕下力士</td>
            <td>冠军之路 1楼｜广播(丰缘之声)｜Lv.44<br>冠军之路 2楼｜广播(丰缘之声)｜Lv.45<br>冠军之路 3楼｜广播(丰缘之声)｜Lv.45<br>冰雪小径 1楼｜广播(丰缘之声)｜Lv.37<br>冰雪小径 地下1楼｜广播(丰缘之声)｜Lv.37<br>冰雪小径 地下2楼｜广播(丰缘之声)｜Lv.37<br>冰雪小径 地下3楼｜广播(丰缘之声)｜Lv.40<br>华蓝洞窟 1楼｜广播(丰缘之声)｜Lv.55<br>华蓝洞窟 地下1楼｜广播(丰缘之声)｜Lv.57<br>华蓝洞窟 地下2楼｜广播(丰缘之声)｜Lv.46<br>双子岛 1楼｜广播(丰缘之声)｜Lv.57<br>双子岛 地下1楼｜广播(丰缘之声)｜Lv.57<br>双子岛 地下2楼｜广播(丰缘之声)｜Lv.57<br>双子岛 地下3楼｜广播(丰缘之声)｜Lv.58<br>双子岛 地下4楼｜广播(丰缘之声)｜Lv.60<br>呆呆兽之井 1楼｜广播(丰缘之声)｜Lv.7<br>呆呆兽之井 地下2楼｜广播(丰缘之声)｜Lv.28<br>地鼠洞穴｜广播(丰缘之声)｜Lv.50<br>岩山隧道 1楼｜广播(丰缘之声)｜Lv.47<br>岩山隧道 地下1楼｜广播(丰缘之声)｜Lv.48<br>擂钵山 地下1楼｜广播(丰缘之声)｜Lv.18<br>擂钵山（中央房间）｜广播(丰缘之声)｜Lv.20<br>擂钵山（瀑布上方房间）｜广播(丰缘之声)｜Lv.39<br>擂钵山（瀑布房间）｜广播(丰缘之声)｜Lv.20<br>断崖洞窟｜广播(丰缘之声)｜Lv.32<br>月见山 1楼｜广播(丰缘之声)｜Lv.50<br>月见山 2楼｜广播(丰缘之声)｜Lv.50<br>漩涡岛 1楼｜广播(丰缘之声)｜Lv.40<br>漩涡岛 地下1楼｜广播(丰缘之声)｜Lv.42<br>漩涡岛 地下2楼｜广播(丰缘之声)｜Lv.43<br>漩涡岛 地下3楼（俯瞰洛奇亚房间的岩架）｜广播(丰缘之声)｜Lv.42<br>白银山 1楼｜广播(丰缘之声)｜Lv.65<br>白银山 3楼｜广播(丰缘之声)｜Lv.72<br>白银山 4楼｜广播(丰缘之声)｜Lv.77<br>白银山（山腰）｜广播(丰缘之声)｜Lv.67<br>白银山（山顶雪地）｜广播(丰缘之声)｜Lv.66<br>白银山（火焰鸟房间）｜广播(丰缘之声)｜Lv.70<br>白银山（达人带房间）｜广播(丰缘之声)｜Lv.65<br>白银山（达人带房间）｜草地（白天）｜Lv.67｜10%<br>连接洞窟 1楼｜广播(丰缘之声)｜Lv.8<br>连接洞窟 地下1楼｜广播(丰缘之声)｜Lv.9<br>连接洞窟 地下2楼｜广播(丰缘之声)｜Lv.28<br>都城瀑布｜广播(丰缘之声)｜Lv.40<br>黑暗洞穴（31号道路入口）｜广播(丰缘之声)｜Lv.4<br>黑暗洞穴（45号道路入口）｜广播(丰缘之声)｜Lv.43</td>
        </tr>
        <tr>
            <td>297</td>
            <td><img src="https://www.serebii.net/pokemon/art/297.png"></td>
            <td>铁掌力士</td>
            <td>白银山（山腰）｜草地（夜晚）｜Lv.68｜10%<br>进化｜由幕下力士升级（等级 24）</td>
        </tr>
        <tr>
            <td>298</td>
            <td><img src="https://www.serebii.net/pokemon/art/298.png"></td>
            <td>露力丽*</td>
            <td>白银山（山腰）｜草地（夜晚）｜Lv.72｜1%</td>
        </tr>
        <tr>
            <td>299</td>
            <td><img src="https://www.serebii.net/pokemon/art/299.png"></td>
            <td>朝北鼻</td>
            <td>白银山 1楼｜草地（夜晚）｜Lv.65｜10%<br>连接洞窟 地下1楼｜草地（全天）｜Lv.9｜10%</td>
        </tr>
        <tr>
            <td>300</td>
            <td><img src="https://www.serebii.net/pokemon/art/300.png"></td>
            <td>向尾喵</td>
            <td>39号道路｜草地（全天）｜Lv.19｜10%<br>白银山（外部·宝可梦中心附近）｜草地（白天）｜Lv.64｜10%</td>
        </tr>
        <tr>
            <td>301</td>
            <td><img src="https://www.serebii.net/pokemon/art/301.png"></td>
            <td>优雅猫</td>
            <td>白银山（外部·宝可梦中心附近）｜草地（夜晚）｜Lv.64｜10%<br>进化｜由向尾喵使用道具（月之石）</td>
        </tr>
        <tr>
            <td>302</td>
            <td><img src="https://www.serebii.net/pokemon/art/302.png"></td>
            <td>勾魂眼</td>
            <td>9号道路｜草地大量出现｜Lv.49<br>喇叭芽之塔 2楼｜草地（夜晚）｜Lv.5｜10%<br>白银山 1楼｜草地（夜晚）｜Lv.65｜10%<br>铃铛塔 10楼｜草地（夜晚）｜Lv.44｜10%<br>铃铛塔 3楼｜草地（夜晚）｜Lv.40｜10%</td>
        </tr>
        <tr>
            <td>303</td>
            <td><img src="https://www.serebii.net/pokemon/art/303.png"></td>
            <td>大嘴娃*</td>
            <td>9号道路｜草地（全天）｜Lv.49｜10%<br>9号道路｜草地（全天）｜Lv.52｜5%<br>铃铛塔 10楼｜草地（白天）｜Lv.44｜10%</td>
        </tr>
        <tr>
            <td>304</td>
            <td><img src="https://www.serebii.net/pokemon/art/304.png"></td>
            <td>可可多拉</td>
            <td>断崖洞窟｜草地（夜晚）｜Lv.32｜20%</td>
        </tr>
        <tr>
            <td>305</td>
            <td><img src="https://www.serebii.net/pokemon/art/305.png"></td>
            <td>可多拉</td>
            <td>断崖洞窟｜草地（白天）｜Lv.33｜10%<br>进化｜由可可多拉升级（等级 32）</td>
        </tr>
        <tr>
            <td>306</td>
            <td><img src="https://www.serebii.net/pokemon/art/306.png"></td>
            <td>波士可多拉</td>
            <td>白银山 4楼｜草地（白天）｜Lv.84｜1%<br>进化｜由可多拉升级（等级 42）</td>
        </tr>
        <tr>
            <td>307</td>
            <td><img src="https://www.serebii.net/pokemon/art/307.png"></td>
            <td>玛沙那</td>
            <td>喇叭芽之塔 2楼｜广播(神奥之声)｜Lv.3<br>喇叭芽之塔 3楼｜广播(神奥之声)｜Lv.3<br>烧焦塔 1楼｜广播(神奥之声)｜Lv.20<br>烧焦塔 地下1楼｜广播(神奥之声)｜Lv.100<br>白银山 4楼｜草地（白天）｜Lv.80｜10%<br>铃铛塔 10楼｜广播(神奥之声)｜Lv.44<br>铃铛塔 2楼｜广播(神奥之声)｜Lv.40<br>铃铛塔 3楼｜广播(神奥之声)｜Lv.40<br>铃铛塔 4楼｜广播(神奥之声)｜Lv.40<br>铃铛塔 5楼｜广播(神奥之声)｜Lv.40<br>铃铛塔 6楼｜广播(神奥之声)｜Lv.40<br>铃铛塔 7楼｜广播(神奥之声)｜Lv.40<br>铃铛塔 8楼｜广播(神奥之声)｜Lv.40<br>铃铛塔 9楼｜广播(神奥之声)｜Lv.42</td>
        </tr>
        <tr>
            <td>308</td>
            <td><img src="https://www.serebii.net/pokemon/art/308.png"></td>
            <td>恰雷姆</td>
            <td>白银山 4楼｜草地（夜晚）｜Lv.80｜10%<br>进化｜由玛沙那升级（等级 37）</td>
        </tr>
        <tr>
            <td>309</td>
            <td><img src="https://www.serebii.net/pokemon/art/309.png"></td>
            <td>落雷兽</td>
            <td>黑暗洞穴（31号道路入口）｜草地（夜晚）｜Lv.4｜10%</td>
        </tr>
        <tr>
            <td>310</td>
            <td><img src="https://www.serebii.net/pokemon/art/310.png"></td>
            <td>雷电兽</td>
            <td>45号道路｜草地（夜晚）｜Lv.40｜10%<br>进化｜由落雷兽升级（等级 26）</td>
        </tr>
        <tr>
            <td>311</td>
            <td><img src="https://www.serebii.net/pokemon/art/311.png"></td>
            <td>正电拍拍</td>
            <td>11号道路｜广播(丰缘之声)｜Lv.46<br>14号道路｜广播(丰缘之声)｜Lv.53<br>15号道路｜广播(丰缘之声)｜Lv.53<br>16号道路｜广播(丰缘之声)｜Lv.48<br>17号道路｜广播(丰缘之声)｜Lv.50<br>18号道路｜广播(丰缘之声)｜Lv.50<br>1号道路｜广播(丰缘之声)｜Lv.52<br>29号道路｜广播(丰缘之声)｜Lv.2<br>2号道路（北·常磐森林上方）｜广播(丰缘之声)｜Lv.50<br>2号道路（南·常磐森林下方）｜广播(丰缘之声)｜Lv.51<br>33号道路｜广播(丰缘之声)｜Lv.9<br>36号道路｜广播(丰缘之声)｜Lv.15<br>37号道路｜广播(丰缘之声)｜Lv.14<br>38号道路｜广播(丰缘之声)｜Lv.18<br>39号道路｜广播(丰缘之声)｜Lv.19<br>3号道路｜广播(丰缘之声)｜Lv.51<br>46号道路｜广播(丰缘之声)｜Lv.4<br>48号道路｜广播(丰缘之声)｜Lv.25<br>5号道路｜广播(丰缘之声)｜Lv.48<br>7号道路｜广播(丰缘之声)｜Lv.47<br>8号道路｜广播(丰缘之声)｜Lv.47<br>自然公园｜广播(丰缘之声)｜Lv.15<br>黑暗洞穴（31号道路入口）｜草地（白天）｜Lv.4｜10%</td>
        </tr>
        <tr>
            <td>312</td>
            <td><img src="https://www.serebii.net/pokemon/art/312.png"></td>
            <td>负电拍拍</td>
            <td>11号道路｜广播(丰缘之声)｜Lv.46<br>14号道路｜广播(丰缘之声)｜Lv.53<br>15号道路｜广播(丰缘之声)｜Lv.53<br>16号道路｜广播(丰缘之声)｜Lv.48<br>17号道路｜广播(丰缘之声)｜Lv.50<br>18号道路｜广播(丰缘之声)｜Lv.50<br>1号道路｜广播(丰缘之声)｜Lv.52<br>29号道路｜广播(丰缘之声)｜Lv.2<br>2号道路（北·常磐森林上方）｜广播(丰缘之声)｜Lv.50<br>2号道路（南·常磐森林下方）｜广播(丰缘之声)｜Lv.51<br>33号道路｜广播(丰缘之声)｜Lv.9<br>36号道路｜广播(丰缘之声)｜Lv.15<br>37号道路｜广播(丰缘之声)｜Lv.14<br>38号道路｜广播(丰缘之声)｜Lv.18<br>39号道路｜广播(丰缘之声)｜Lv.19<br>3号道路｜广播(丰缘之声)｜Lv.51<br>46号道路｜广播(丰缘之声)｜Lv.4<br>48号道路｜广播(丰缘之声)｜Lv.25<br>5号道路｜广播(丰缘之声)｜Lv.48<br>7号道路｜广播(丰缘之声)｜Lv.47<br>8号道路｜广播(丰缘之声)｜Lv.47<br>自然公园｜广播(丰缘之声)｜Lv.15<br>黑暗洞穴（31号道路入口）｜草地（白天）｜Lv.4｜20%</td>
        </tr>
        <tr>
            <td>313</td>
            <td><img src="https://www.serebii.net/pokemon/art/313.png"></td>
            <td>电萤虫</td>
            <td>44号道路｜草地（白天/夜晚）｜Lv.35｜10%</td>
        </tr>
        <tr>
            <td>314</td>
            <td><img src="https://www.serebii.net/pokemon/art/314.png"></td>
            <td>甜甜萤</td>
            <td>44号道路｜草地（白天/夜晚）｜Lv.34｜20%</td>
        </tr>
        <tr>
            <td>315</td>
            <td><img src="https://www.serebii.net/pokemon/art/315.png"></td>
            <td>毒蔷薇</td>
            <td>44号道路｜草地（白天）｜Lv.34｜20%<br>进化｜由含羞苞白天亲密度</td>
        </tr>
        <tr>
            <td>316</td>
            <td><img src="https://www.serebii.net/pokemon/art/316.png"></td>
            <td>溶食兽</td>
            <td>3号道路｜草地（全天）｜Lv.55｜20%<br>44号道路｜草地（夜晚）｜Lv.34｜10%</td>
        </tr>
        <tr>
            <td>317</td>
            <td><img src="https://www.serebii.net/pokemon/art/317.png"></td>
            <td>吞食兽</td>
            <td>44号道路｜草地（夜晚）｜Lv.40｜4%<br>进化｜由溶食兽升级（等级 26）</td>
        </tr>
        <tr>
            <td>318</td>
            <td><img src="https://www.serebii.net/pokemon/art/318.png"></td>
            <td>利牙鱼</td>
            <td>愤怒之湖｜冲浪｜Lv.5–40｜30%<br>浅葱市｜厉害钓竿｜Lv.40｜15%<br>浅葱市｜好钓竿｜Lv.20｜15%<br>白银山 1楼｜冲浪｜Lv.30–40｜4%</td>
        </tr>
        <tr>
            <td>319</td>
            <td><img src="https://www.serebii.net/pokemon/art/319.png"></td>
            <td>巨牙鲨</td>
            <td>43号道路｜冲浪｜Lv.5–40｜5%<br>白银山（外部·宝可梦中心附近）｜冲浪｜Lv.30–40｜4%<br>进化｜由利牙鱼升级（等级 30）</td>
        </tr>
        <tr>
            <td>320</td>
            <td><img src="https://www.serebii.net/pokemon/art/320.png"></td>
            <td>吼吼鲸</td>
            <td>40号道路｜冲浪｜Lv.20–40｜5%<br>擂钵山 地下1楼｜冲浪｜Lv.10–40｜30%<br>断崖之门｜冲浪｜Lv.30–40｜30%</td>
        </tr>
        <tr>
            <td>321</td>
            <td><img src="https://www.serebii.net/pokemon/art/321.png"></td>
            <td>吼鲸王</td>
            <td>擂钵山（瀑布房间）｜冲浪｜Lv.10–40｜30%<br>白银山 4楼｜冲浪｜Lv.30–40｜1%<br>进化｜由吼吼鲸升级（等级 40）</td>
        </tr>
        <tr>
            <td>322</td>
            <td><img src="https://www.serebii.net/pokemon/art/322.png"></td>
            <td>呆火驼</td>
            <td>常磐森林｜广播(丰缘之声)｜Lv.50<br>擂钵山（瀑布房间）｜草地（白天）｜Lv.20｜20%<br>栎树林｜广播(丰缘之声)｜Lv.8</td>
        </tr>
        <tr>
            <td>323</td>
            <td><img src="https://www.serebii.net/pokemon/art/323.png"></td>
            <td>喷火驼</td>
            <td>擂钵山（瀑布房间）｜草地（夜晚）｜Lv.25｜4%<br>进化｜由呆火驼升级（等级 33）</td>
        </tr>
        <tr>
            <td>324</td>
            <td><img src="https://www.serebii.net/pokemon/art/324.png"></td>
            <td>煤炭龟</td>
            <td>擂钵山（瀑布房间）｜草地（夜晚）｜Lv.20｜20%<br>黑暗洞穴（45号道路入口）｜草地（全天）｜Lv.40｜5%<br>黑暗洞穴（45号道路入口）｜草地（全天）｜Lv.45｜10%</td>
        </tr>
        <tr>
            <td>325</td>
            <td><img src="https://www.serebii.net/pokemon/art/325.png"></td>
            <td>跳跳猪</td>
            <td>42号道路｜草地（白天）｜Lv.19｜10%<br>常磐森林｜广播(丰缘之声)｜Lv.50<br>栎树林｜广播(丰缘之声)｜Lv.8</td>
        </tr>
        <tr>
            <td>326</td>
            <td><img src="https://www.serebii.net/pokemon/art/326.png"></td>
            <td>噗噗猪</td>
            <td>42号道路｜草地（夜晚）｜Lv.24｜5%<br>进化｜由跳跳猪升级（等级 32）</td>
        </tr>
        <tr>
            <td>327</td>
            <td><img src="https://www.serebii.net/pokemon/art/327.png"></td>
            <td>晃晃斑</td>
            <td>42号道路｜草地（夜晚）｜Lv.19｜20%<br>42号道路｜草地（夜晚）｜Lv.24｜5%<br>喇叭芽之塔 2楼｜广播(丰缘之声)｜Lv.3<br>喇叭芽之塔 3楼｜广播(丰缘之声)｜Lv.3<br>烧焦塔 1楼｜广播(丰缘之声)｜Lv.20<br>烧焦塔 地下1楼｜广播(丰缘之声)｜Lv.100<br>铃铛塔 10楼｜广播(丰缘之声)｜Lv.44<br>铃铛塔 2楼｜广播(丰缘之声)｜Lv.40<br>铃铛塔 3楼｜广播(丰缘之声)｜Lv.40<br>铃铛塔 4楼｜广播(丰缘之声)｜Lv.40<br>铃铛塔 5楼｜广播(丰缘之声)｜Lv.40<br>铃铛塔 6楼｜广播(丰缘之声)｜Lv.40<br>铃铛塔 7楼｜广播(丰缘之声)｜Lv.40<br>铃铛塔 8楼｜广播(丰缘之声)｜Lv.40<br>铃铛塔 9楼｜广播(丰缘之声)｜Lv.42</td>
        </tr>
        <tr>
            <td>328</td>
            <td><img src="https://www.serebii.net/pokemon/art/328.png"></td>
            <td>大颚蚁</td>
            <td>29号道路｜草地（白天）｜Lv.2｜10%</td>
        </tr>
        <tr>
            <td>329</td>
            <td><img src="https://www.serebii.net/pokemon/art/329.png"></td>
            <td>超音波幼虫</td>
            <td>29号道路｜草地（白天）｜Lv.2｜5%<br>进化｜由大颚蚁升级（等级 35）</td>
        </tr>
        <tr>
            <td>330</td>
            <td><img src="https://www.serebii.net/pokemon/art/330.png"></td>
            <td>沙漠蜻蜓</td>
            <td>47号道路｜草地（夜晚）｜Lv.41｜4%<br>47号道路｜草地（夜晚）｜Lv.43｜1%<br>进化｜由超音波幼虫升级（等级 45）</td>
        </tr>
        <tr>
            <td>331</td>
            <td><img src="https://www.serebii.net/pokemon/art/331.png"></td>
            <td>刺球仙人掌</td>
            <td>47号道路｜草地（夜晚）｜Lv.41｜10%<br>48号道路｜草地（白天）｜Lv.24｜10%</td>
        </tr>
        <tr>
            <td>332</td>
            <td><img src="https://www.serebii.net/pokemon/art/332.png"></td>
            <td>梦歌仙人掌</td>
            <td>47号道路｜草地（早晨/白天）｜Lv.43｜1%<br>进化｜由刺球仙人掌升级（等级 32）</td>
        </tr>
        <tr>
            <td>333</td>
            <td><img src="https://www.serebii.net/pokemon/art/333.png"></td>
            <td>青绵鸟</td>
            <td>42号道路｜草地（白天/夜晚）｜Lv.20｜10%<br>45号道路｜草地大量出现｜Lv.37</td>
        </tr>
        <tr>
            <td>334</td>
            <td><img src="https://www.serebii.net/pokemon/art/334.png"></td>
            <td>七夕青鸟</td>
            <td>42号道路｜草地（白天/夜晚）｜Lv.24｜1%<br>进化｜由青绵鸟升级（等级 35）</td>
        </tr>
        <tr>
            <td>335</td>
            <td><img src="https://www.serebii.net/pokemon/art/335.png"></td>
            <td>猫鼬斩</td>
            <td>38号道路｜草地（白天）｜Lv.18｜20%</td>
        </tr>
        <tr>
            <td>336</td>
            <td><img src="https://www.serebii.net/pokemon/art/336.png"></td>
            <td>饭匙蛇</td>
            <td>38号道路｜草地（白天）｜Lv.18｜20%<br>3号道路｜草地（全天）｜Lv.55｜10%</td>
        </tr>
        <tr>
            <td>337</td>
            <td><img src="https://www.serebii.net/pokemon/art/337.png"></td>
            <td>月石</td>
            <td>37号道路｜草地（夜晚）｜Lv.14｜10%</td>
        </tr>
        <tr>
            <td>338</td>
            <td><img src="https://www.serebii.net/pokemon/art/338.png"></td>
            <td>太阳岩</td>
            <td>37号道路｜草地（白天）｜Lv.14｜10%<br>43号道路｜草地（白天）｜Lv.24｜8%</td>
        </tr>
        <tr>
            <td>339</td>
            <td><img src="https://www.serebii.net/pokemon/art/339.png"></td>
            <td>泥泥鳅</td>
            <td>35号道路｜冲浪｜Lv.10–40｜30%<br>白银山 3楼｜冲浪｜Lv.35–45｜30%</td>
        </tr>
        <tr>
            <td>340</td>
            <td><img src="https://www.serebii.net/pokemon/art/340.png"></td>
            <td>鲶鱼王</td>
            <td>呆呆兽之井 地下2楼｜冲浪｜Lv.15–40｜30%<br>桔梗市｜厉害钓竿大量出现｜Lv.40<br>白银山 3楼｜冲浪｜Lv.30–40｜4%<br>进化｜由泥泥鳅升级（等级 30）</td>
        </tr>
        <tr>
            <td>341</td>
            <td><img src="https://www.serebii.net/pokemon/art/341.png"></td>
            <td>龙虾小兵</td>
            <td>呆呆兽之井 1楼｜冲浪｜Lv.15–40｜30%<br>白银山（火焰鸟房间）｜冲浪｜Lv.35–45｜30%<br>连接洞窟 地下2楼｜草地（早晨/白天）｜Lv.28｜10%</td>
        </tr>
        <tr>
            <td>342</td>
            <td><img src="https://www.serebii.net/pokemon/art/342.png"></td>
            <td>铁螯龙虾</td>
            <td>白银山（火焰鸟房间）｜冲浪｜Lv.30–50｜4%<br>连接洞窟 地下2楼｜冲浪｜Lv.15–40｜5%<br>连接洞窟 地下2楼｜草地（夜晚）｜Lv.28｜10%<br>进化｜由龙虾小兵升级（等级 30）</td>
        </tr>
        <tr>
            <td>343</td>
            <td><img src="https://www.serebii.net/pokemon/art/343.png"></td>
            <td>天秤偶</td>
            <td>3号道路｜草地大量出现｜Lv.51<br>连接洞窟 地下1楼｜草地（白天）｜Lv.9｜10%</td>
        </tr>
        <tr>
            <td>344</td>
            <td><img src="https://www.serebii.net/pokemon/art/344.png"></td>
            <td>念力土偶</td>
            <td>连接洞窟 地下1楼｜草地（夜晚）｜Lv.11｜5%<br>进化｜由天秤偶升级（等级 36）</td>
        </tr>
        <tr>
            <td>345</td>
            <td><img src="https://www.serebii.net/pokemon/art/345.png"></td>
            <td>触手百合</td>
            <td>岩山隧道 地下1楼｜碎岩｜Lv.20｜90%<br>月见山（外部·皮皮活跃时）｜冲浪｜Lv.30–40｜30%<br>连接洞窟 1楼｜草地（夜晚）｜Lv.8｜10%</td>
        </tr>
        <tr>
            <td>346</td>
            <td><img src="https://www.serebii.net/pokemon/art/346.png"></td>
            <td>摇篮百合</td>
            <td>月见山（外部·皮皮活跃时）｜冲浪｜Lv.35–40｜5%<br>连接洞窟 1楼｜草地（白天）｜Lv.11｜1%<br>进化｜由触手百合升级（等级 40）</td>
        </tr>
        <tr>
            <td>347</td>
            <td><img src="https://www.serebii.net/pokemon/art/347.png"></td>
            <td>太古羽虫</td>
            <td>32号道路｜草地（白天）｜Lv.4｜10%<br>岩山隧道 地下1楼｜碎岩｜Lv.20｜10%<br>月见山（外部）｜冲浪｜Lv.30–40｜30%</td>
        </tr>
        <tr>
            <td>348</td>
            <td><img src="https://www.serebii.net/pokemon/art/348.png"></td>
            <td>太古盔甲</td>
            <td>32号道路｜草地（夜晚）｜Lv.10｜1%<br>月见山（外部）｜冲浪｜Lv.35–40｜5%<br>进化｜由太古羽虫升级（等级 40）</td>
        </tr>
        <tr>
            <td>349</td>
            <td><img src="https://www.serebii.net/pokemon/art/349.png"></td>
            <td>丑丑鱼</td>
            <td>若叶镇｜冲浪｜Lv.10–40｜30%<br>连接洞窟 地下2楼｜厉害钓竿｜Lv.40｜15%<br>连接洞窟 地下2楼｜好钓竿｜Lv.20｜15%<br>黑暗洞穴（45号道路入口）｜冲浪｜Lv.5–40｜30%<br>龙穴｜冲浪｜Lv.15–45｜5%</td>
        </tr>
        <tr>
            <td>350</td>
            <td><img src="https://www.serebii.net/pokemon/art/350.png"></td>
            <td>美纳斯</td>
            <td>吉花市｜冲浪｜Lv.10–40｜30%<br>烟墨市｜冲浪｜Lv.2–45｜1%<br>黑暗洞穴（45号道路入口）｜冲浪｜Lv.2–40｜5%<br>进化｜由丑丑鱼亲密度</td>
        </tr>
        <tr>
            <td>351</td>
            <td><img src="https://www.serebii.net/pokemon/art/351.png"></td>
            <td>飘浮泡泡</td>
            <td>30号道路｜草地（白天）｜Lv.3｜20%<br>33号道路｜草地（全天）｜Lv.11｜5%<br>33号道路｜草地（全天）｜Lv.9｜10%</td>
        </tr>
        <tr>
            <td>352</td>
            <td><img src="https://www.serebii.net/pokemon/art/352.png"></td>
            <td>变隐龙</td>
            <td>30号道路｜草地（夜晚）｜Lv.3｜10%<br>43号道路｜草地（全天）｜Lv.22｜10%<br>43号道路｜草地（全天）｜Lv.24｜5%</td>
        </tr>
        <tr>
            <td>353</td>
            <td><img src="https://www.serebii.net/pokemon/art/353.png"></td>
            <td>怨影娃娃</td>
            <td>喇叭芽之塔 2楼｜草地（夜晚）｜Lv.4｜5%<br>喇叭芽之塔 2楼｜草地（夜晚）｜Lv.5｜10%<br>喇叭芽之塔 3楼｜草地（夜晚）｜Lv.5｜10%<br>喇叭芽之塔 3楼｜草地（夜晚）｜Lv.8｜5%<br>烧焦塔 1楼｜草地（夜晚）｜Lv.20｜10%<br>铃铛塔 4楼｜草地（夜晚）｜Lv.40｜20%</td>
        </tr>
        <tr>
            <td>354</td>
            <td><img src="https://www.serebii.net/pokemon/art/354.png"></td>
            <td>诅咒娃娃</td>
            <td>烧焦塔 地下1楼｜草地（夜晚）｜Lv.19｜10%<br>铃铛塔 5楼｜草地（夜晚）｜Lv.40｜20%<br>进化｜由怨影娃娃升级（等级 37）</td>
        </tr>
        <tr>
            <td>355</td>
            <td><img src="https://www.serebii.net/pokemon/art/355.png"></td>
            <td>夜巡灵</td>
            <td>喇叭芽之塔 2楼｜草地（夜晚）｜Lv.4｜20%<br>铃铛塔 2楼｜草地（夜晚）｜Lv.40｜10%<br>铃铛塔 6楼｜草地（夜晚）｜Lv.40｜20%</td>
        </tr>
        <tr>
            <td>356</td>
            <td><img src="https://www.serebii.net/pokemon/art/356.png"></td>
            <td>彷徨夜灵</td>
            <td>铃铛塔 3楼｜草地（夜晚）｜Lv.40｜5%<br>铃铛塔 7楼｜草地（夜晚）｜Lv.40｜20%<br>进化｜由夜巡灵升级（等级 37）</td>
        </tr>
        <tr>
            <td>357</td>
            <td><img src="https://www.serebii.net/pokemon/art/357.png"></td>
            <td>热带龙</td>
            <td>32号道路｜草地（白天）｜Lv.10｜5%<br>39号道路｜草地（夜晚）｜Lv.19｜10%</td>
        </tr>
        <tr>
            <td>358</td>
            <td><img src="https://www.serebii.net/pokemon/art/358.png"></td>
            <td>风铃铃</td>
            <td>铃铛塔 3楼｜草地（白天）｜Lv.40｜10%<br>进化｜由铃铛响夜晚亲密度</td>
        </tr>
        <tr>
            <td>359</td>
            <td><img src="https://www.serebii.net/pokemon/art/359.png"></td>
            <td>阿勃梭鲁</td>
            <td>冠军之路 1楼｜广播(丰缘之声)｜Lv.44<br>冠军之路 2楼｜广播(丰缘之声)｜Lv.45<br>冠军之路 3楼｜广播(丰缘之声)｜Lv.45<br>冰雪小径 1楼｜广播(丰缘之声)｜Lv.37<br>冰雪小径 地下1楼｜广播(丰缘之声)｜Lv.37<br>冰雪小径 地下2楼｜广播(丰缘之声)｜Lv.37<br>冰雪小径 地下3楼｜广播(丰缘之声)｜Lv.40<br>华蓝洞窟 1楼｜广播(丰缘之声)｜Lv.55<br>华蓝洞窟 地下1楼｜广播(丰缘之声)｜Lv.57<br>华蓝洞窟 地下2楼｜广播(丰缘之声)｜Lv.46<br>双子岛 1楼｜广播(丰缘之声)｜Lv.57<br>双子岛 地下1楼｜广播(丰缘之声)｜Lv.57<br>双子岛 地下2楼｜广播(丰缘之声)｜Lv.57<br>双子岛 地下3楼｜广播(丰缘之声)｜Lv.58<br>双子岛 地下4楼｜广播(丰缘之声)｜Lv.60<br>呆呆兽之井 1楼｜广播(丰缘之声)｜Lv.7<br>呆呆兽之井 地下2楼｜广播(丰缘之声)｜Lv.28<br>地鼠洞穴｜广播(丰缘之声)｜Lv.50<br>岩山隧道 1楼｜广播(丰缘之声)｜Lv.47<br>岩山隧道 地下1楼｜广播(丰缘之声)｜Lv.48<br>擂钵山 地下1楼｜广播(丰缘之声)｜Lv.18<br>擂钵山（中央房间）｜广播(丰缘之声)｜Lv.20<br>擂钵山（瀑布上方房间）｜广播(丰缘之声)｜Lv.39<br>擂钵山（瀑布房间）｜广播(丰缘之声)｜Lv.20<br>断崖洞窟｜广播(丰缘之声)｜Lv.32<br>月见山 1楼｜广播(丰缘之声)｜Lv.50<br>月见山 2楼｜广播(丰缘之声)｜Lv.50<br>漩涡岛 1楼｜广播(丰缘之声)｜Lv.40<br>漩涡岛 1楼｜草地（白天）｜Lv.40｜10%<br>漩涡岛 地下1楼｜广播(丰缘之声)｜Lv.42<br>漩涡岛 地下2楼｜广播(丰缘之声)｜Lv.43<br>漩涡岛 地下3楼（俯瞰洛奇亚房间的岩架）｜广播(丰缘之声)｜Lv.42<br>白银山 1楼｜广播(丰缘之声)｜Lv.65<br>白银山 3楼｜广播(丰缘之声)｜Lv.72<br>白银山 4楼｜广播(丰缘之声)｜Lv.77<br>白银山（山腰）｜广播(丰缘之声)｜Lv.67<br>白银山（山顶雪地）｜广播(丰缘之声)｜Lv.66<br>白银山（火焰鸟房间）｜广播(丰缘之声)｜Lv.70<br>白银山（达人带房间）｜广播(丰缘之声)｜Lv.65<br>连接洞窟 1楼｜广播(丰缘之声)｜Lv.8<br>连接洞窟 地下1楼｜广播(丰缘之声)｜Lv.9<br>连接洞窟 地下2楼｜广播(丰缘之声)｜Lv.28<br>都城瀑布｜广播(丰缘之声)｜Lv.40<br>铃铛塔 2楼｜草地（白天）｜Lv.40｜10%<br>黑暗洞穴（31号道路入口）｜广播(丰缘之声)｜Lv.4<br>黑暗洞穴（45号道路入口）｜广播(丰缘之声)｜Lv.43</td>
        </tr>
        <tr>
            <td>360</td>
            <td><img src="https://www.serebii.net/pokemon/art/360.png"></td>
            <td>小果然</td>
            <td>漩涡岛 1楼｜草地（夜晚）｜Lv.40｜10%</td>
        </tr>
        <tr>
            <td>361</td>
            <td><img src="https://www.serebii.net/pokemon/art/361.png"></td>
            <td>雪童子</td>
            <td>冰雪小径 1楼｜草地（全天）｜Lv.40｜10%<br>冰雪小径 1楼｜草地（全天）｜Lv.42｜5%<br>冰雪小径 地下1楼｜草地（夜晚）｜Lv.37｜10%</td>
        </tr>
        <tr>
            <td>362</td>
            <td><img src="https://www.serebii.net/pokemon/art/362.png"></td>
            <td>冰鬼护</td>
            <td>冰雪小径 地下2楼｜草地（夜晚）｜Lv.42｜5%<br>进化｜由雪童子升级（等级 42）</td>
        </tr>
        <tr>
            <td>363</td>
            <td><img src="https://www.serebii.net/pokemon/art/363.png"></td>
            <td>海豹球</td>
            <td>冰雪小径 地下2楼｜草地（全天）｜Lv.40｜10%<br>冰雪小径 地下2楼｜草地（全天）｜Lv.42｜5%<br>黑暗洞穴（31号道路入口）｜冲浪｜Lv.2–40｜4%</td>
        </tr>
        <tr>
            <td>364</td>
            <td><img src="https://www.serebii.net/pokemon/art/364.png"></td>
            <td>海魔狮</td>
            <td>冰雪小径 地下2楼｜草地（白天）｜Lv.40｜10%<br>黑暗洞穴（31号道路入口）｜冲浪｜Lv.2–40｜5%<br>黑暗洞穴（31号道路入口）｜冲浪｜Lv.5–40｜30%<br>进化｜由海豹球升级（等级 32）</td>
        </tr>
        <tr>
            <td>365</td>
            <td><img src="https://www.serebii.net/pokemon/art/365.png"></td>
            <td>帝牙海狮</td>
            <td>冰雪小径 1楼｜草地（白天）｜Lv.40｜10%<br>黑暗洞穴（31号道路入口）｜冲浪｜Lv.2–40｜1%<br>进化｜由海魔狮升级（等级 44）</td>
        </tr>
        <tr>
            <td>366</td>
            <td><img src="https://www.serebii.net/pokemon/art/366.png"></td>
            <td>珍珠贝</td>
            <td>19号道路｜冲浪大量出现｜Lv.45–55<br>30号道路｜冲浪｜Lv.10–40｜30%<br>45号道路｜冲浪｜Lv.10–40｜30%</td>
        </tr>
        <tr>
            <td>367</td>
            <td><img src="https://www.serebii.net/pokemon/art/367.png"></td>
            <td>猎斑鱼</td>
            <td>31号道路｜冲浪｜Lv.10–50｜30%<br>42号道路｜冲浪｜Lv.15–40｜5%<br>45号道路｜冲浪｜Lv.2–40｜4%<br>进化｜由珍珠贝升级并学会招式（攀瀑）</td>
        </tr>
        <tr>
            <td>368</td>
            <td><img src="https://www.serebii.net/pokemon/art/368.png"></td>
            <td>樱花鱼</td>
            <td>31号道路｜冲浪｜Lv.15–50｜5%<br>42号道路｜冲浪｜Lv.15–40｜4%<br>45号道路｜冲浪｜Lv.2–40｜1%<br>进化｜由珍珠贝升级并学会招式（冲浪）</td>
        </tr>
        <tr>
            <td>369</td>
            <td><img src="https://www.serebii.net/pokemon/art/369.png"></td>
            <td>古空棘鱼</td>
            <td>12号道路｜厉害钓竿大量出现｜Lv.40<br>桔梗市｜冲浪｜Lv.10–40｜30%<br>湛蓝市｜冲浪｜Lv.15–40｜5%<br>漩涡岛 地下2楼｜冲浪｜Lv.15–40｜30%</td>
        </tr>
        <tr>
            <td>370</td>
            <td><img src="https://www.serebii.net/pokemon/art/370.png"></td>
            <td>爱心鱼</td>
            <td>27号道路｜冲浪大量出现｜Lv.20–50<br>湛蓝市｜冲浪｜Lv.10–40｜30%<br>漩涡岛 1楼｜冲浪｜Lv.15–30｜5%<br>阿露福遗迹（外部）｜冲浪｜Lv.15–40｜30%</td>
        </tr>
        <tr>
            <td>371</td>
            <td><img src="https://www.serebii.net/pokemon/art/371.png"></td>
            <td>宝贝龙</td>
            <td>冠军之路 2楼｜草地（全天）｜Lv.50｜5%<br>连接洞窟 1楼｜草地（白天）｜Lv.8｜10%</td>
        </tr>
        <tr>
            <td>372</td>
            <td><img src="https://www.serebii.net/pokemon/art/372.png"></td>
            <td>甲壳龙</td>
            <td>双子岛 地下4楼｜草地（夜晚）｜Lv.65｜4%<br>连接洞窟 1楼｜草地（夜晚）｜Lv.11｜5%<br>进化｜由宝贝龙升级（等级 30）</td>
        </tr>
        <tr>
            <td>373</td>
            <td><img src="https://www.serebii.net/pokemon/art/373.png"></td>
            <td>暴飞龙</td>
            <td>白银山（火焰鸟房间）｜草地（夜晚）｜Lv.74｜10%<br>进化｜由甲壳龙升级（等级 50）</td>
        </tr>
        <tr>
            <td>374</td>
            <td><img src="https://www.serebii.net/pokemon/art/374.png"></td>
            <td>铁哑铃</td>
            <td>常磐森林｜草地（夜晚）｜Lv.50｜10%</td>
        </tr>
        <tr>
            <td>375</td>
            <td><img src="https://www.serebii.net/pokemon/art/375.png"></td>
            <td>金属怪</td>
            <td>冠军之路 3楼｜草地（夜晚）｜Lv.45｜10%<br>进化｜由铁哑铃升级（等级 20）</td>
        </tr>
        <tr>
            <td>376</td>
            <td><img src="https://www.serebii.net/pokemon/art/376.png"></td>
            <td>巨金怪</td>
            <td>冠军之路 3楼｜草地（夜晚）｜Lv.45｜10%<br>进化｜由金属怪升级（等级 45）</td>
        </tr>
        <tr>
            <td>377</td>
            <td><img src="https://www.serebii.net/pokemon/art/377.png"></td>
            <td>雷吉洛克</td>
            <td>冠军之路 2楼｜草地（夜晚）｜Lv.50｜1%<br>岩山隧道 1楼｜草地（全天）｜Lv.53｜1%</td>
        </tr>
        <tr>
            <td>378</td>
            <td><img src="https://www.serebii.net/pokemon/art/378.png"></td>
            <td>雷吉艾斯</td>
            <td>双子岛 地下3楼｜草地（全天）｜Lv.62｜1%<br>双子岛 地下4楼｜草地（夜晚）｜Lv.65｜5%</td>
        </tr>
        <tr>
            <td>379</td>
            <td><img src="https://www.serebii.net/pokemon/art/379.png"></td>
            <td>雷吉斯奇鲁</td>
            <td>地鼠洞穴｜草地（夜晚）｜Lv.55｜1%<br>白银山（达人带房间）｜草地（全天）｜Lv.73｜1%</td>
        </tr>
        <tr>
            <td>380</td>
            <td><img src="https://www.serebii.net/pokemon/art/380.png"></td>
            <td>拉帝亚斯</td>
            <td>常磐森林｜草地（白天）｜Lv.60｜4%</td>
        </tr>
        <tr>
            <td>381</td>
            <td><img src="https://www.serebii.net/pokemon/art/381.png"></td>
            <td>拉帝欧斯</td>
            <td>18号道路｜草地（全天）｜Lv.55｜1%<br>常磐森林｜草地（白天）｜Lv.60｜5%</td>
        </tr>
        <tr>
            <td>382</td>
            <td><img src="https://www.serebii.net/pokemon/art/382.png"></td>
            <td>盖欧卡</td>
            <td>都城瀑布｜冲浪｜Lv.20–45｜1%</td>
        </tr>
        <tr>
            <td>383</td>
            <td><img src="https://www.serebii.net/pokemon/art/383.png"></td>
            <td>固拉多</td>
            <td>冠军之路 1楼｜草地（早晨）｜Lv.47｜1%<br>冠军之路 2楼｜草地（全天）｜Lv.50｜1%</td>
        </tr>
        <tr>
            <td>384</td>
            <td><img src="https://www.serebii.net/pokemon/art/384.png"></td>
            <td>烈空坐</td>
            <td>28号道路｜草地（早晨/夜晚）｜Lv.66｜1%<br>白银山（外部·宝可梦中心附近）｜草地（全天）｜Lv.69｜1%</td>
        </tr>
        <tr>
            <td>385</td>
            <td><img src="https://www.serebii.net/pokemon/art/385.png"></td>
            <td>基拉祈</td>
            <td>27号道路｜草地（早晨/夜晚）｜Lv.45｜1%<br>月见山 1楼｜草地（全天）｜Lv.55｜1%<br>月见山 2楼｜草地（全天）｜Lv.55｜1%</td>
        </tr>
        <tr>
            <td>386</td>
            <td><img src="https://www.serebii.net/pokemon/art/386.png"></td>
            <td>代欧奇希斯</td>
            <td>26号道路｜草地（夜晚）｜Lv.45｜1%<br>冠军之路 3楼｜草地（全天）｜Lv.50｜1%</td>
        </tr>
        <tr>
            <td>387</td>
            <td><img src="https://www.serebii.net/pokemon/art/387.png"></td>
            <td>草苗龟</td>
            <td>11号道路｜草地（全天）｜Lv.46｜10%<br>32号道路｜草地（早晨）｜Lv.6｜10%<br>常磐森林｜草地（夜晚）｜Lv.60｜5%</td>
        </tr>
        <tr>
            <td>388</td>
            <td><img src="https://www.serebii.net/pokemon/art/388.png"></td>
            <td>树林龟</td>
            <td>2号道路（北·常磐森林上方）｜草地（夜晚）｜Lv.60｜4%<br>进化｜由草苗龟升级（等级 18）</td>
        </tr>
        <tr>
            <td>389</td>
            <td><img src="https://www.serebii.net/pokemon/art/389.png"></td>
            <td>土台龟</td>
            <td>18号道路｜草地（白天）｜Lv.55｜5%<br>进化｜由树林龟升级（等级 32）</td>
        </tr>
        <tr>
            <td>390</td>
            <td><img src="https://www.serebii.net/pokemon/art/390.png"></td>
            <td>小火焰猴</td>
            <td>2号道路（北·常磐森林上方）｜草地（夜晚）｜Lv.55｜10%<br>32号道路｜草地（早晨）｜Lv.4｜10%<br>7号道路｜草地（全天）｜Lv.45｜10%</td>
        </tr>
        <tr>
            <td>391</td>
            <td><img src="https://www.serebii.net/pokemon/art/391.png"></td>
            <td>猛火猴</td>
            <td>25号道路｜草地（白天）｜Lv.50｜10%<br>进化｜由小火焰猴升级（等级 14）</td>
        </tr>
        <tr>
            <td>392</td>
            <td><img src="https://www.serebii.net/pokemon/art/392.png"></td>
            <td>烈焰猴</td>
            <td>21号道路｜草地（夜晚）｜Lv.60｜5%<br>进化｜由猛火猴升级（等级 36）</td>
        </tr>
        <tr>
            <td>393</td>
            <td><img src="https://www.serebii.net/pokemon/art/393.png"></td>
            <td>波加曼</td>
            <td>22号道路｜草地（白天）｜Lv.53｜10%<br>24号道路｜草地（全天）｜Lv.50｜10%<br>32号道路｜草地（早晨）｜Lv.10｜9%<br>40号道路｜冲浪｜Lv.20–40｜30%</td>
        </tr>
        <tr>
            <td>394</td>
            <td><img src="https://www.serebii.net/pokemon/art/394.png"></td>
            <td>波皇子</td>
            <td>21号道路｜草地（夜晚）｜Lv.50｜10%<br>浅葱市｜冲浪｜Lv.15–40｜5%<br>进化｜由波加曼升级（等级 16）</td>
        </tr>
        <tr>
            <td>395</td>
            <td><img src="https://www.serebii.net/pokemon/art/395.png"></td>
            <td>帝王拿波</td>
            <td>21号道路｜草地（白天）｜Lv.50｜10%<br>缘朱市｜冲浪｜Lv.10–40｜30%<br>进化｜由波皇子升级（等级 36）</td>
        </tr>
        <tr>
            <td>396</td>
            <td><img src="https://www.serebii.net/pokemon/art/396.png"></td>
            <td>姆克儿</td>
            <td>22号道路｜草地（白天）｜Lv.55｜10%</td>
        </tr>
        <tr>
            <td>397</td>
            <td><img src="https://www.serebii.net/pokemon/art/397.png"></td>
            <td>姆克鸟</td>
            <td>24号道路｜草地（白天）｜Lv.55｜5%<br>华蓝洞窟 1楼｜草地（白天）｜Lv.55｜10%<br>进化｜由姆克儿升级（等级 14）</td>
        </tr>
        <tr>
            <td>398</td>
            <td><img src="https://www.serebii.net/pokemon/art/398.png"></td>
            <td>姆克鹰</td>
            <td>华蓝洞窟 1楼｜草地（夜晚）｜Lv.55｜10%<br>进化｜由姆克鸟升级（等级 34）</td>
        </tr>
        <tr>
            <td>399</td>
            <td><img src="https://www.serebii.net/pokemon/art/399.png"></td>
            <td>大牙狸</td>
            <td>10号道路｜广播(神奥之声)｜Lv.48<br>13号道路｜广播(神奥之声)｜Lv.50<br>21号道路｜广播(神奥之声)｜Lv.50<br>21号道路｜草地（早晨）｜Lv.50｜10%<br>22号道路｜广播(神奥之声)｜Lv.53<br>24号道路｜广播(神奥之声)｜Lv.50<br>25号道路｜广播(神奥之声)｜Lv.50<br>26号道路｜广播(神奥之声)｜Lv.42<br>27号道路｜广播(神奥之声)｜Lv.42<br>28号道路｜广播(神奥之声)｜Lv.61<br>30号道路｜广播(神奥之声)｜Lv.2<br>32号道路｜广播(神奥之声)｜Lv.6<br>34号道路｜广播(神奥之声)｜Lv.10<br>34号道路｜草地（白天）｜Lv.11｜10%<br>35号道路｜广播(神奥之声)｜Lv.15<br>42号道路｜广播(神奥之声)｜Lv.19<br>43号道路｜广播(神奥之声)｜Lv.21<br>44号道路｜广播(神奥之声)｜Lv.34<br>45号道路｜广播(神奥之声)｜Lv.37<br>47号道路｜广播(神奥之声)｜Lv.41<br>4号道路｜广播(神奥之声)｜Lv.50<br>6号道路｜广播(神奥之声)｜Lv.43<br>9号道路｜广播(神奥之声)｜Lv.49<br>白银山（外部·宝可梦中心附近）｜广播(神奥之声)｜Lv.64<br>阿露福遗迹（外部）｜广播(神奥之声)｜Lv.27</td>
        </tr>
        <tr>
            <td>400</td>
            <td><img src="https://www.serebii.net/pokemon/art/400.png"></td>
            <td>大尾狸</td>
            <td>18号道路｜草地（早晨）｜Lv.50｜10%<br>34号道路｜冲浪｜Lv.29–40｜1%<br>连接洞窟 地下2楼｜冲浪｜Lv.15–40｜1%<br>进化｜由大牙狸升级（等级 15）</td>
        </tr>
        <tr>
            <td>401</td>
            <td><img src="https://www.serebii.net/pokemon/art/401.png"></td>
            <td>圆法师</td>
            <td>18号道路｜草地（白天）｜Lv.50｜10%<br>常磐森林｜草地大量出现｜Lv.50</td>
        </tr>
        <tr>
            <td>402</td>
            <td><img src="https://www.serebii.net/pokemon/art/402.png"></td>
            <td>音箱蟀</td>
            <td>18号道路｜草地（早晨）｜Lv.50｜10%<br>进化｜由圆法师升级（等级 10）</td>
        </tr>
        <tr>
            <td>403</td>
            <td><img src="https://www.serebii.net/pokemon/art/403.png"></td>
            <td>小猫怪</td>
            <td>11号道路｜广播(神奥之声)｜Lv.46<br>14号道路｜广播(神奥之声)｜Lv.53<br>15号道路｜广播(神奥之声)｜Lv.53<br>16号道路｜广播(神奥之声)｜Lv.48<br>17号道路｜广播(神奥之声)｜Lv.50<br>18号道路｜广播(神奥之声)｜Lv.50<br>1号道路｜广播(神奥之声)｜Lv.52<br>29号道路｜广播(神奥之声)｜Lv.2<br>2号道路（北·常磐森林上方）｜广播(神奥之声)｜Lv.50<br>2号道路（南·常磐森林下方）｜广播(神奥之声)｜Lv.51<br>33号道路｜广播(神奥之声)｜Lv.9<br>36号道路｜广播(神奥之声)｜Lv.15<br>37号道路｜广播(神奥之声)｜Lv.14<br>38号道路｜广播(神奥之声)｜Lv.18<br>39号道路｜广播(神奥之声)｜Lv.19<br>3号道路｜广播(神奥之声)｜Lv.51<br>46号道路｜广播(神奥之声)｜Lv.4<br>48号道路｜广播(神奥之声)｜Lv.25<br>4号道路｜草地（夜晚）｜Lv.50｜20%<br>5号道路｜广播(神奥之声)｜Lv.48<br>7号道路｜广播(神奥之声)｜Lv.47<br>8号道路｜广播(神奥之声)｜Lv.47<br>自然公园｜广播(神奥之声)｜Lv.15</td>
        </tr>
        <tr>
            <td>404</td>
            <td><img src="https://www.serebii.net/pokemon/art/404.png"></td>
            <td>勒克猫</td>
            <td>4号道路｜草地（白天）｜Lv.50｜10%<br>进化｜由小猫怪升级（等级 15）</td>
        </tr>
        <tr>
            <td>405</td>
            <td><img src="https://www.serebii.net/pokemon/art/405.png"></td>
            <td>伦琴猫</td>
            <td>8号道路｜草地（白天）｜Lv.51｜1%<br>进化｜由勒克猫升级（等级 30）</td>
        </tr>
        <tr>
            <td>406</td>
            <td><img src="https://www.serebii.net/pokemon/art/406.png"></td>
            <td>含羞苞</td>
            <td>8号道路｜草地（白天）｜Lv.47｜20%<br>常磐森林｜广播(神奥之声)｜Lv.50<br>栎树林｜广播(神奥之声)｜Lv.8</td>
        </tr>
        <tr>
            <td>407</td>
            <td><img src="https://www.serebii.net/pokemon/art/407.png"></td>
            <td>罗丝雷朵</td>
            <td>8号道路｜草地（夜晚）｜Lv.47｜10%<br>进化｜由毒蔷薇使用道具（光之石）</td>
        </tr>
        <tr>
            <td>408</td>
            <td><img src="https://www.serebii.net/pokemon/art/408.png"></td>
            <td>头盖龙</td>
            <td>华蓝洞窟 地下2楼｜碎岩｜Lv.20｜90%<br>岩山隧道 地下1楼｜草地（夜晚）｜Lv.50｜10%</td>
        </tr>
        <tr>
            <td>409</td>
            <td><img src="https://www.serebii.net/pokemon/art/409.png"></td>
            <td>战槌龙</td>
            <td>岩山隧道 地下1楼｜草地（白天）｜Lv.50｜10%<br>进化｜由头盖龙升级（等级 30）</td>
        </tr>
        <tr>
            <td>410</td>
            <td><img src="https://www.serebii.net/pokemon/art/410.png"></td>
            <td>盾甲龙</td>
            <td>华蓝洞窟 地下2楼｜碎岩｜Lv.20｜10%<br>岩山隧道 1楼｜草地（白天）｜Lv.50｜10%</td>
        </tr>
        <tr>
            <td>411</td>
            <td><img src="https://www.serebii.net/pokemon/art/411.png"></td>
            <td>护城龙</td>
            <td>岩山隧道 1楼｜草地（夜晚）｜Lv.50｜10%<br>进化｜由盾甲龙升级（等级 30）</td>
        </tr>
        <tr>
            <td>412</td>
            <td><img src="https://www.serebii.net/pokemon/art/412.png"></td>
            <td>结草儿</td>
            <td>31号道路｜草地（白天）｜Lv.3｜10%</td>
        </tr>
        <tr>
            <td>413</td>
            <td><img src="https://www.serebii.net/pokemon/art/413.png"></td>
            <td>结草贵妇</td>
            <td>31号道路｜草地（夜晚）｜Lv.3｜10%<br>进化｜由结草儿升级（雌性）（等级 20）</td>
        </tr>
        <tr>
            <td>414</td>
            <td><img src="https://www.serebii.net/pokemon/art/414.png"></td>
            <td>绅士蛾</td>
            <td>31号道路｜草地（夜晚）｜Lv.5｜10%<br>进化｜由结草儿升级（雄性）（等级 20）</td>
        </tr>
        <tr>
            <td>415</td>
            <td><img src="https://www.serebii.net/pokemon/art/415.png"></td>
            <td>三蜜蜂</td>
            <td>31号道路｜草地（白天）｜Lv.4｜10%</td>
        </tr>
        <tr>
            <td>416</td>
            <td><img src="https://www.serebii.net/pokemon/art/416.png"></td>
            <td>蜂女王</td>
            <td>31号道路｜草地（白天）｜Lv.5｜5%<br>进化｜由三蜜蜂升级（雌性）（等级 21）</td>
        </tr>
        <tr>
            <td>417</td>
            <td><img src="https://www.serebii.net/pokemon/art/417.png"></td>
            <td>帕奇利兹</td>
            <td>烧焦塔 1楼｜草地（白天）｜Lv.20｜10%</td>
        </tr>
        <tr>
            <td>418</td>
            <td><img src="https://www.serebii.net/pokemon/art/418.png"></td>
            <td>泳圈鼬</td>
            <td>10号道路｜广播(神奥之声)｜Lv.48<br>13号道路｜广播(神奥之声)｜Lv.50<br>21号道路｜广播(神奥之声)｜Lv.50<br>22号道路｜广播(神奥之声)｜Lv.53<br>24号道路｜广播(神奥之声)｜Lv.50<br>25号道路｜广播(神奥之声)｜Lv.50<br>26号道路｜广播(神奥之声)｜Lv.42<br>27号道路｜广播(神奥之声)｜Lv.42<br>28号道路｜广播(神奥之声)｜Lv.61<br>30号道路｜广播(神奥之声)｜Lv.2<br>32号道路｜广播(神奥之声)｜Lv.6<br>34号道路｜广播(神奥之声)｜Lv.10<br>35号道路｜广播(神奥之声)｜Lv.15<br>42号道路｜广播(神奥之声)｜Lv.19<br>43号道路｜广播(神奥之声)｜Lv.21<br>44号道路｜广播(神奥之声)｜Lv.34<br>45号道路｜广播(神奥之声)｜Lv.37<br>47号道路｜广播(神奥之声)｜Lv.41<br>4号道路｜广播(神奥之声)｜Lv.50<br>6号道路｜广播(神奥之声)｜Lv.43<br>9号道路｜广播(神奥之声)｜Lv.49<br>烧焦塔 地下1楼｜草地（白天）｜Lv.19｜10%<br>白银山（外部·宝可梦中心附近）｜广播(神奥之声)｜Lv.64<br>连接洞窟 地下1楼｜冲浪｜Lv.10–40｜5%<br>阿露福遗迹（外部）｜广播(神奥之声)｜Lv.27</td>
        </tr>
        <tr>
            <td>419</td>
            <td><img src="https://www.serebii.net/pokemon/art/419.png"></td>
            <td>浮潜鼬</td>
            <td>连接洞窟 1楼｜冲浪｜Lv.10–40｜5%<br>铃铛塔 2楼｜草地（白天）｜Lv.40｜20%<br>进化｜由泳圈鼬升级（等级 26）</td>
        </tr>
        <tr>
            <td>420</td>
            <td><img src="https://www.serebii.net/pokemon/art/420.png"></td>
            <td>樱花宝</td>
            <td>38号道路｜草地（夜晚）｜Lv.18｜20%</td>
        </tr>
        <tr>
            <td>421</td>
            <td><img src="https://www.serebii.net/pokemon/art/421.png"></td>
            <td>樱花儿</td>
            <td>39号道路｜草地（夜晚）｜Lv.19｜20%<br>进化｜由樱花宝升级（等级 25）</td>
        </tr>
        <tr>
            <td>422</td>
            <td><img src="https://www.serebii.net/pokemon/art/422.png"></td>
            <td>无壳海兔</td>
            <td>漩涡岛 1楼｜草地（夜晚）｜Lv.40｜10%<br>阿露福遗迹（外部）｜冲浪｜Lv.10–40｜1%</td>
        </tr>
        <tr>
            <td>423</td>
            <td><img src="https://www.serebii.net/pokemon/art/423.png"></td>
            <td>海兔兽</td>
            <td>19号道路｜冲浪｜Lv.45–55｜5%<br>32号道路｜冲浪｜Lv.36–40｜1%<br>漩涡岛 1楼｜草地（白天）｜Lv.40｜10%<br>进化｜由无壳海兔升级（等级 30）</td>
        </tr>
        <tr>
            <td>424</td>
            <td><img src="https://www.serebii.net/pokemon/art/424.png"></td>
            <td>双尾怪手</td>
            <td>漩涡岛 地下1楼｜草地（白天）｜Lv.44｜10%<br>进化｜由长尾怪手升级并学会招式（二连击）</td>
        </tr>
        <tr>
            <td>425</td>
            <td><img src="https://www.serebii.net/pokemon/art/425.png"></td>
            <td>飘飘球</td>
            <td>喇叭芽之塔 2楼｜草地（夜晚）｜Lv.4｜10%<br>铃铛塔 10楼｜草地（夜晚）｜Lv.44｜10%<br>铃铛塔 10楼｜草地（夜晚）｜Lv.47｜5%<br>铃铛塔 2楼｜草地（夜晚）｜Lv.40｜15%<br>铃铛塔 3楼｜草地（夜晚）｜Lv.40｜15%<br>铃铛塔 4楼｜草地（夜晚）｜Lv.40｜10%<br>铃铛塔 4楼｜草地（夜晚）｜Lv.45｜5%<br>铃铛塔 5楼｜草地（夜晚）｜Lv.40｜10%<br>铃铛塔 5楼｜草地（夜晚）｜Lv.45｜5%<br>铃铛塔 6楼｜草地（夜晚）｜Lv.40｜10%<br>铃铛塔 6楼｜草地（夜晚）｜Lv.45｜5%<br>铃铛塔 7楼｜草地（夜晚）｜Lv.40｜15%<br>铃铛塔 8楼｜草地（夜晚）｜Lv.42｜15%<br>铃铛塔 9楼｜草地（夜晚）｜Lv.42｜15%</td>
        </tr>
        <tr>
            <td>426</td>
            <td><img src="https://www.serebii.net/pokemon/art/426.png"></td>
            <td>随风球</td>
            <td>铃铛塔 4楼｜草地（夜晚）｜Lv.45｜5%<br>铃铛塔 8楼｜草地（夜晚）｜Lv.40｜20%<br>进化｜由飘飘球升级（等级 28）</td>
        </tr>
        <tr>
            <td>427</td>
            <td><img src="https://www.serebii.net/pokemon/art/427.png"></td>
            <td>卷卷耳</td>
            <td>25号道路｜草地大量出现｜Lv.50<br>栎树林｜草地（白天）｜Lv.8｜10%</td>
        </tr>
        <tr>
            <td>428</td>
            <td><img src="https://www.serebii.net/pokemon/art/428.png"></td>
            <td>长耳兔</td>
            <td>35号道路｜草地（白天/夜晚）｜Lv.16｜1%<br>进化｜由卷卷耳亲密度</td>
        </tr>
        <tr>
            <td>429</td>
            <td><img src="https://www.serebii.net/pokemon/art/429.png"></td>
            <td>梦妖魔</td>
            <td>铃铛塔 3楼｜草地（夜晚）｜Lv.40｜10%<br>铃铛塔 4楼｜草地（夜晚）｜Lv.40｜10%<br>进化｜由梦妖使用道具（暗之石）</td>
        </tr>
        <tr>
            <td>430</td>
            <td><img src="https://www.serebii.net/pokemon/art/430.png"></td>
            <td>乌鸦头头</td>
            <td>铃铛塔 4楼｜草地（白天）｜Lv.40｜10%<br>进化｜由黑暗鸦使用道具（暗之石）</td>
        </tr>
        <tr>
            <td>431</td>
            <td><img src="https://www.serebii.net/pokemon/art/431.png"></td>
            <td>魅力喵</td>
            <td>13号道路｜草地（全天）｜Lv.50｜10%<br>13号道路｜草地（全天）｜Lv.52｜5%<br>铃铛塔 5楼｜草地（白天）｜Lv.40｜10%</td>
        </tr>
        <tr>
            <td>432</td>
            <td><img src="https://www.serebii.net/pokemon/art/432.png"></td>
            <td>东施喵</td>
            <td>铃铛塔 6楼｜草地（白天）｜Lv.40｜10%<br>进化｜由魅力喵升级（等级 38）</td>
        </tr>
        <tr>
            <td>433</td>
            <td><img src="https://www.serebii.net/pokemon/art/433.png"></td>
            <td>铃铛响</td>
            <td>冠军之路 1楼｜广播(神奥之声)｜Lv.44<br>冠军之路 2楼｜广播(神奥之声)｜Lv.45<br>冠军之路 3楼｜广播(神奥之声)｜Lv.45<br>冰雪小径 1楼｜广播(神奥之声)｜Lv.37<br>冰雪小径 地下1楼｜广播(神奥之声)｜Lv.37<br>冰雪小径 地下2楼｜广播(神奥之声)｜Lv.37<br>冰雪小径 地下3楼｜广播(神奥之声)｜Lv.40<br>华蓝洞窟 1楼｜广播(神奥之声)｜Lv.55<br>华蓝洞窟 地下1楼｜广播(神奥之声)｜Lv.57<br>华蓝洞窟 地下2楼｜广播(神奥之声)｜Lv.46<br>双子岛 1楼｜广播(神奥之声)｜Lv.57<br>双子岛 地下1楼｜广播(神奥之声)｜Lv.57<br>双子岛 地下2楼｜广播(神奥之声)｜Lv.57<br>双子岛 地下3楼｜广播(神奥之声)｜Lv.58<br>双子岛 地下4楼｜广播(神奥之声)｜Lv.60<br>呆呆兽之井 1楼｜广播(神奥之声)｜Lv.7<br>呆呆兽之井 地下2楼｜广播(神奥之声)｜Lv.28<br>地鼠洞穴｜广播(神奥之声)｜Lv.50<br>岩山隧道 1楼｜广播(神奥之声)｜Lv.47<br>岩山隧道 地下1楼｜广播(神奥之声)｜Lv.48<br>擂钵山 地下1楼｜广播(神奥之声)｜Lv.18<br>擂钵山（中央房间）｜广播(神奥之声)｜Lv.20<br>擂钵山（瀑布上方房间）｜广播(神奥之声)｜Lv.39<br>擂钵山（瀑布房间）｜广播(神奥之声)｜Lv.20<br>断崖洞窟｜广播(神奥之声)｜Lv.32<br>月见山 1楼｜广播(神奥之声)｜Lv.50<br>月见山 2楼｜广播(神奥之声)｜Lv.50<br>漩涡岛 1楼｜广播(神奥之声)｜Lv.40<br>漩涡岛 地下1楼｜广播(神奥之声)｜Lv.42<br>漩涡岛 地下2楼｜广播(神奥之声)｜Lv.43<br>漩涡岛 地下3楼（俯瞰洛奇亚房间的岩架）｜广播(神奥之声)｜Lv.42<br>白银山 1楼｜广播(神奥之声)｜Lv.65<br>白银山 3楼｜广播(神奥之声)｜Lv.72<br>白银山 4楼｜广播(神奥之声)｜Lv.77<br>白银山（山腰）｜广播(神奥之声)｜Lv.67<br>白银山（山顶雪地）｜广播(神奥之声)｜Lv.66<br>白银山（火焰鸟房间）｜广播(神奥之声)｜Lv.70<br>白银山（达人带房间）｜广播(神奥之声)｜Lv.65<br>连接洞窟 1楼｜广播(神奥之声)｜Lv.8<br>连接洞窟 地下1楼｜广播(神奥之声)｜Lv.9<br>连接洞窟 地下2楼｜广播(神奥之声)｜Lv.28<br>都城瀑布｜广播(神奥之声)｜Lv.40<br>铃铛塔 7楼｜草地（白天）｜Lv.40｜10%<br>黑暗洞穴（31号道路入口）｜广播(神奥之声)｜Lv.4<br>黑暗洞穴（45号道路入口）｜广播(神奥之声)｜Lv.43</td>
        </tr>
        <tr>
            <td>434</td>
            <td><img src="https://www.serebii.net/pokemon/art/434.png"></td>
            <td>臭鼬噗</td>
            <td>14号道路｜草地（全天）｜Lv.52｜15%<br>铃铛塔 8楼｜草地（白天）｜Lv.42｜10%</td>
        </tr>
        <tr>
            <td>435</td>
            <td><img src="https://www.serebii.net/pokemon/art/435.png"></td>
            <td>坦克臭鼬</td>
            <td>铃铛塔 8楼｜草地（白天）｜Lv.42｜5%<br>进化｜由臭鼬噗升级（等级 34）</td>
        </tr>
        <tr>
            <td>436</td>
            <td><img src="https://www.serebii.net/pokemon/art/436.png"></td>
            <td>铜镜怪</td>
            <td>冠军之路 1楼｜广播(神奥之声)｜Lv.44<br>冠军之路 2楼｜广播(神奥之声)｜Lv.45<br>冠军之路 3楼｜广播(神奥之声)｜Lv.45<br>冰雪小径 1楼｜广播(神奥之声)｜Lv.37<br>冰雪小径 地下1楼｜广播(神奥之声)｜Lv.37<br>冰雪小径 地下2楼｜广播(神奥之声)｜Lv.37<br>冰雪小径 地下3楼｜广播(神奥之声)｜Lv.40<br>华蓝洞窟 1楼｜广播(神奥之声)｜Lv.55<br>华蓝洞窟 地下1楼｜广播(神奥之声)｜Lv.57<br>华蓝洞窟 地下2楼｜广播(神奥之声)｜Lv.46<br>双子岛 1楼｜广播(神奥之声)｜Lv.57<br>双子岛 地下1楼｜广播(神奥之声)｜Lv.57<br>双子岛 地下2楼｜广播(神奥之声)｜Lv.57<br>双子岛 地下3楼｜广播(神奥之声)｜Lv.58<br>双子岛 地下4楼｜广播(神奥之声)｜Lv.60<br>呆呆兽之井 1楼｜广播(神奥之声)｜Lv.7<br>呆呆兽之井 地下2楼｜广播(神奥之声)｜Lv.28<br>地鼠洞穴｜广播(神奥之声)｜Lv.50<br>岩山隧道 1楼｜广播(神奥之声)｜Lv.47<br>岩山隧道 地下1楼｜广播(神奥之声)｜Lv.48<br>擂钵山 地下1楼｜广播(神奥之声)｜Lv.18<br>擂钵山（中央房间）｜广播(神奥之声)｜Lv.20<br>擂钵山（瀑布上方房间）｜广播(神奥之声)｜Lv.39<br>擂钵山（瀑布房间）｜广播(神奥之声)｜Lv.20<br>断崖洞窟｜广播(神奥之声)｜Lv.32<br>月见山 1楼｜广播(神奥之声)｜Lv.50<br>月见山 2楼｜广播(神奥之声)｜Lv.50<br>漩涡岛 1楼｜广播(神奥之声)｜Lv.40<br>漩涡岛 地下1楼｜广播(神奥之声)｜Lv.42<br>漩涡岛 地下2楼｜广播(神奥之声)｜Lv.43<br>漩涡岛 地下3楼（俯瞰洛奇亚房间的岩架）｜广播(神奥之声)｜Lv.42<br>白银山 1楼｜广播(神奥之声)｜Lv.65<br>白银山 3楼｜广播(神奥之声)｜Lv.72<br>白银山 4楼｜广播(神奥之声)｜Lv.77<br>白银山（山腰）｜广播(神奥之声)｜Lv.67<br>白银山（山顶雪地）｜广播(神奥之声)｜Lv.66<br>白银山（火焰鸟房间）｜广播(神奥之声)｜Lv.70<br>白银山（达人带房间）｜广播(神奥之声)｜Lv.65<br>连接洞窟 1楼｜广播(神奥之声)｜Lv.8<br>连接洞窟 地下1楼｜广播(神奥之声)｜Lv.9<br>连接洞窟 地下2楼｜广播(神奥之声)｜Lv.28<br>都城瀑布｜广播(神奥之声)｜Lv.40<br>铃铛塔 2楼｜草地（白天）｜Lv.40｜10%<br>黑暗洞穴（31号道路入口）｜广播(神奥之声)｜Lv.4<br>黑暗洞穴（45号道路入口）｜广播(神奥之声)｜Lv.43</td>
        </tr>
        <tr>
            <td>437</td>
            <td><img src="https://www.serebii.net/pokemon/art/437.png"></td>
            <td>青铜钟</td>
            <td>铃铛塔 3楼｜草地（白天）｜Lv.40｜5%<br>进化｜由铜镜怪升级（等级 33）</td>
        </tr>
        <tr>
            <td>438</td>
            <td><img src="https://www.serebii.net/pokemon/art/438.png"></td>
            <td>盆才怪</td>
            <td>34号道路｜草地（白天）｜Lv.10｜20%</td>
        </tr>
        <tr>
            <td>439</td>
            <td><img src="https://www.serebii.net/pokemon/art/439.png"></td>
            <td>魔尼尼*</td>
            <td>34号道路｜草地（白天）｜Lv.10｜10%</td>
        </tr>
        <tr>
            <td>440</td>
            <td><img src="https://www.serebii.net/pokemon/art/440.png"></td>
            <td>小福蛋</td>
            <td>34号道路｜草地（白天）｜Lv.11｜20%</td>
        </tr>
        <tr>
            <td>441</td>
            <td><img src="https://www.serebii.net/pokemon/art/441.png"></td>
            <td>聒噪鸟</td>
            <td>34号道路｜草地（夜晚）｜Lv.10｜10%<br>喇叭芽之塔 2楼｜广播(神奥之声)｜Lv.3<br>喇叭芽之塔 3楼｜广播(神奥之声)｜Lv.3<br>烧焦塔 1楼｜广播(神奥之声)｜Lv.20<br>烧焦塔 地下1楼｜广播(神奥之声)｜Lv.100<br>铃铛塔 10楼｜广播(神奥之声)｜Lv.44<br>铃铛塔 2楼｜广播(神奥之声)｜Lv.40<br>铃铛塔 3楼｜广播(神奥之声)｜Lv.40<br>铃铛塔 4楼｜广播(神奥之声)｜Lv.40<br>铃铛塔 5楼｜广播(神奥之声)｜Lv.40<br>铃铛塔 6楼｜广播(神奥之声)｜Lv.40<br>铃铛塔 7楼｜广播(神奥之声)｜Lv.40<br>铃铛塔 8楼｜广播(神奥之声)｜Lv.40<br>铃铛塔 9楼｜广播(神奥之声)｜Lv.42</td>
        </tr>
        <tr>
            <td>442</td>
            <td><img src="https://www.serebii.net/pokemon/art/442.png"></td>
            <td>花岩怪</td>
            <td>喇叭芽之塔 3楼｜草地（夜晚）｜Lv.4｜10%<br>栎树林｜草地（夜晚）｜Lv.8｜10%<br>烧焦塔 1楼｜草地（夜晚）｜Lv.20｜15%<br>铃铛塔 5楼｜草地（夜晚）｜Lv.40｜10%</td>
        </tr>
        <tr>
            <td>443</td>
            <td><img src="https://www.serebii.net/pokemon/art/443.png"></td>
            <td>圆陆鲨</td>
            <td>呆呆兽之井 地下2楼｜草地（夜晚）｜Lv.28｜10%<br>地鼠洞穴｜草地（全天）｜Lv.50｜10%<br>地鼠洞穴｜草地（全天）｜Lv.55｜5%</td>
        </tr>
        <tr>
            <td>444</td>
            <td><img src="https://www.serebii.net/pokemon/art/444.png"></td>
            <td>尖牙陆鲨</td>
            <td>呆呆兽之井 1楼｜草地（夜晚）｜Lv.7｜10%<br>漩涡岛 地下3楼（俯瞰洛奇亚房间的岩架）｜草地（夜晚）｜Lv.45｜10%<br>进化｜由圆陆鲨升级（等级 24）</td>
        </tr>
        <tr>
            <td>445</td>
            <td><img src="https://www.serebii.net/pokemon/art/445.png"></td>
            <td>烈咬陆鲨</td>
            <td>擂钵山（瀑布上方房间）｜草地（夜晚）｜Lv.43｜5%<br>进化｜由尖牙陆鲨升级（等级 48）</td>
        </tr>
        <tr>
            <td>446</td>
            <td><img src="https://www.serebii.net/pokemon/art/446.png"></td>
            <td>小卡比兽</td>
            <td>25号道路｜草地（夜晚）｜Lv.50｜10%</td>
        </tr>
        <tr>
            <td>447</td>
            <td><img src="https://www.serebii.net/pokemon/art/447.png"></td>
            <td>利欧路</td>
            <td>24号道路｜草地（夜晚）｜Lv.50｜10%<br>8号道路｜草地（全天）｜Lv.45｜10%<br>8号道路｜草地（全天）｜Lv.51｜4%</td>
        </tr>
        <tr>
            <td>448</td>
            <td><img src="https://www.serebii.net/pokemon/art/448.png"></td>
            <td>路卡利欧</td>
            <td>17号道路｜草地（夜晚）｜Lv.55｜5%<br>进化｜由利欧路白天亲密度</td>
        </tr>
        <tr>
            <td>449</td>
            <td><img src="https://www.serebii.net/pokemon/art/449.png"></td>
            <td>沙河马</td>
            <td>15号道路｜草地（夜晚）｜Lv.53｜10%</td>
        </tr>
        <tr>
            <td>450</td>
            <td><img src="https://www.serebii.net/pokemon/art/450.png"></td>
            <td>河马兽</td>
            <td>15号道路｜草地（白天）｜Lv.53｜10%<br>进化｜由沙河马升级（等级 34）</td>
        </tr>
        <tr>
            <td>451</td>
            <td><img src="https://www.serebii.net/pokemon/art/451.png"></td>
            <td>钳尾蝎</td>
            <td>6号道路｜草地（白天）｜Lv.43｜10%</td>
        </tr>
        <tr>
            <td>452</td>
            <td><img src="https://www.serebii.net/pokemon/art/452.png"></td>
            <td>龙王蝎</td>
            <td>6号道路｜草地（夜晚）｜Lv.44｜10%<br>进化｜由钳尾蝎升级（等级 40）</td>
        </tr>
        <tr>
            <td>453</td>
            <td><img src="https://www.serebii.net/pokemon/art/453.png"></td>
            <td>不良蛙</td>
            <td>15号道路｜草地（全天）｜Lv.52｜15%<br>5号道路｜草地（白天）｜Lv.48｜10%</td>
        </tr>
        <tr>
            <td>454</td>
            <td><img src="https://www.serebii.net/pokemon/art/454.png"></td>
            <td>毒骷蛙</td>
            <td>5号道路｜草地（夜晚）｜Lv.48｜20%<br>进化｜由不良蛙升级（等级 37）</td>
        </tr>
        <tr>
            <td>455</td>
            <td><img src="https://www.serebii.net/pokemon/art/455.png"></td>
            <td>尖牙笼</td>
            <td>5号道路｜草地（夜晚）｜Lv.50｜10%<br>常磐森林｜广播(神奥之声)｜Lv.50<br>栎树林｜广播(神奥之声)｜Lv.8</td>
        </tr>
        <tr>
            <td>456</td>
            <td><img src="https://www.serebii.net/pokemon/art/456.png"></td>
            <td>荧光鱼</td>
            <td>华蓝洞窟 1楼｜冲浪｜Lv.35–50｜30%<br>桔梗市｜冲浪｜Lv.15–40｜1%<br>浅红市｜厉害钓竿｜Lv.40｜15%<br>浅红市｜好钓竿｜Lv.20｜15%</td>
        </tr>
        <tr>
            <td>457</td>
            <td><img src="https://www.serebii.net/pokemon/art/457.png"></td>
            <td>霓虹鱼</td>
            <td>31号道路｜冲浪｜Lv.32–50｜1%<br>华蓝洞窟 地下1楼｜冲浪｜Lv.50–60｜5%<br>进化｜由荧光鱼升级（等级 31）</td>
        </tr>
        <tr>
            <td>458</td>
            <td><img src="https://www.serebii.net/pokemon/art/458.png"></td>
            <td>小球飞鱼</td>
            <td>30号道路｜冲浪｜Lv.32–40｜1%<br>华蓝洞窟 地下1楼｜冲浪｜Lv.35–60｜30%</td>
        </tr>
        <tr>
            <td>459</td>
            <td><img src="https://www.serebii.net/pokemon/art/459.png"></td>
            <td>雪笠怪</td>
            <td>2号道路（北·常磐森林上方）｜草地（白天）｜Lv.50｜10%<br>双子岛 地下1楼｜草地（全天）｜Lv.60｜10%<br>双子岛 地下1楼｜草地（全天）｜Lv.61｜5%</td>
        </tr>
        <tr>
            <td>460</td>
            <td><img src="https://www.serebii.net/pokemon/art/460.png"></td>
            <td>暴雪王</td>
            <td>冠军之路 2楼｜草地（白天）｜Lv.45｜10%<br>进化｜由雪笠怪升级（等级 40）</td>
        </tr>
        <tr>
            <td>461</td>
            <td><img src="https://www.serebii.net/pokemon/art/461.png"></td>
            <td>玛狃拉</td>
            <td>冰雪小径 地下3楼｜草地（白天）｜Lv.42｜10%<br>进化｜由狃拉夜晚携带道具（锐利之爪）</td>
        </tr>
        <tr>
            <td>462</td>
            <td><img src="https://www.serebii.net/pokemon/art/462.png"></td>
            <td>自爆磁怪</td>
            <td>白银山（火焰鸟房间）｜草地（白天）｜Lv.74｜10%<br>进化｜由三合一磁怪*升级并学会招式（放电）</td>
        </tr>
        <tr>
            <td>463</td>
            <td><img src="https://www.serebii.net/pokemon/art/463.png"></td>
            <td>大舌舔</td>
            <td>白银山（火焰鸟房间）｜草地（白天）｜Lv.75｜10%<br>进化｜由大舌头升级并学会招式（滚动）</td>
        </tr>
        <tr>
            <td>464</td>
            <td><img src="https://www.serebii.net/pokemon/art/464.png"></td>
            <td>超甲狂犀</td>
            <td>白银山 3楼｜草地（白天）｜Lv.75｜10%<br>进化｜由钻角犀兽升级并学会招式（尖石攻击）</td>
        </tr>
        <tr>
            <td>465</td>
            <td><img src="https://www.serebii.net/pokemon/art/465.png"></td>
            <td>巨蔓藤</td>
            <td>白银山 3楼｜草地（夜晚）｜Lv.75｜10%<br>进化｜由蔓藤怪升级并学会招式（原始之力）</td>
        </tr>
        <tr>
            <td>466</td>
            <td><img src="https://www.serebii.net/pokemon/art/466.png"></td>
            <td>电击魔兽</td>
            <td>白银山（山腰）｜草地（夜晚）｜Lv.68｜20%<br>进化｜由电击兽升级并学会招式（十万伏特）</td>
        </tr>
        <tr>
            <td>467</td>
            <td><img src="https://www.serebii.net/pokemon/art/467.png"></td>
            <td>鸭嘴炎兽</td>
            <td>白银山（山腰）｜草地（白天）｜Lv.68｜20%<br>进化｜由鸭嘴火兽升级并学会招式（喷射火焰）</td>
        </tr>
        <tr>
            <td>468</td>
            <td><img src="https://www.serebii.net/pokemon/art/468.png"></td>
            <td>波克基斯*</td>
            <td>26号道路｜草地（夜晚）｜Lv.42｜10%<br>铃铛塔 8楼｜草地（白天）｜Lv.43｜1%<br>进化｜由波克基古*使用道具（光之石）</td>
        </tr>
        <tr>
            <td>469</td>
            <td><img src="https://www.serebii.net/pokemon/art/469.png"></td>
            <td>远古巨蜓</td>
            <td>27号道路｜草地（夜晚）｜Lv.42｜10%<br>进化｜由蜻蜻蜓升级并学会招式（原始之力）</td>
        </tr>
        <tr>
            <td>470</td>
            <td><img src="https://www.serebii.net/pokemon/art/470.png"></td>
            <td>叶伊布</td>
            <td>27号道路｜草地（白天）｜Lv.42｜10%<br>进化｜由伊布使用道具（光之石）</td>
        </tr>
        <tr>
            <td>471</td>
            <td><img src="https://www.serebii.net/pokemon/art/471.png"></td>
            <td>冰伊布</td>
            <td>27号道路｜草地（白天）｜Lv.42｜10%<br>冰雪小径 地下1楼｜草地（夜晚）｜Lv.42｜6%<br>冰雪小径 地下3楼｜草地（夜晚）｜Lv.42｜5%<br>进化｜由伊布使用道具（觉醒之石）</td>
        </tr>
        <tr>
            <td>472</td>
            <td><img src="https://www.serebii.net/pokemon/art/472.png"></td>
            <td>天蝎王</td>
            <td>28号道路｜草地（白天）｜Lv.60｜10%<br>黑暗洞穴（45号道路入口）｜草地（夜晚）｜Lv.43｜10%<br>进化｜由天蝎夜晚携带道具（锐利之牙）</td>
        </tr>
        <tr>
            <td>473</td>
            <td><img src="https://www.serebii.net/pokemon/art/473.png"></td>
            <td>象牙猪</td>
            <td>28号道路｜草地（夜晚）｜Lv.60｜10%<br>冰雪小径 1楼｜草地（夜晚）｜Lv.42｜6%<br>冰雪小径 地下3楼｜草地（夜晚）｜Lv.42｜5%<br>进化｜由长毛猪升级并学会招式（原始之力）</td>
        </tr>
        <tr>
            <td>474</td>
            <td><img src="https://www.serebii.net/pokemon/art/474.png"></td>
            <td>多边兽Ｚ</td>
            <td>黑暗洞穴（45号道路入口）｜草地（白天）｜Lv.43｜10%<br>进化｜由多边兽Ⅱ升级并学会招式（三重攻击）</td>
        </tr>
        <tr>
            <td>475</td>
            <td><img src="https://www.serebii.net/pokemon/art/475.png"></td>
            <td>艾路雷朵</td>
            <td>双子岛 1楼｜草地（白天）｜Lv.60｜10%<br>进化｜由奇鲁莉安*使用道具（雄性）（觉醒之石）</td>
        </tr>
        <tr>
            <td>476</td>
            <td><img src="https://www.serebii.net/pokemon/art/476.png"></td>
            <td>大朝北鼻</td>
            <td>双子岛 1楼｜草地（夜晚）｜Lv.60｜10%<br>进化｜由朝北鼻升级并学会招式（尖石攻击）</td>
        </tr>
        <tr>
            <td>477</td>
            <td><img src="https://www.serebii.net/pokemon/art/477.png"></td>
            <td>黑夜魔灵</td>
            <td>铃铛塔 6楼｜草地（夜晚）｜Lv.40｜10%<br>铃铛塔 8楼｜草地（夜晚）｜Lv.42｜10%<br>进化｜由彷徨夜灵夜晚亲密度</td>
        </tr>
        <tr>
            <td>478</td>
            <td><img src="https://www.serebii.net/pokemon/art/478.png"></td>
            <td>雪妖女</td>
            <td>冰雪小径 地下2楼｜草地（夜晚）｜Lv.40｜10%<br>冰雪小径 地下3楼｜草地（夜晚）｜Lv.40｜10%<br>铃铛塔 5楼｜草地（夜晚）｜Lv.40｜10%<br>铃铛塔 7楼｜草地（夜晚）｜Lv.40｜10%<br>进化｜由雪童子使用道具（雌性）（觉醒之石）</td>
        </tr>
        <tr>
            <td>479</td>
            <td><img src="https://www.serebii.net/pokemon/art/479.png"></td>
            <td>洛托姆</td>
            <td>10号道路｜草地（全天）｜Lv.46｜10%<br>10号道路｜草地（全天）｜Lv.54｜5%<br>喇叭芽之塔 3楼｜草地（夜晚）｜Lv.5｜10%<br>铃铛塔 6楼｜草地（夜晚）｜Lv.40｜10%<br>铃铛塔 7楼｜草地（夜晚）｜Lv.40｜10%</td>
        </tr>
        <tr>
            <td>480</td>
            <td><img src="https://www.serebii.net/pokemon/art/480.png"></td>
            <td>由克希</td>
            <td>漩涡岛 1楼｜草地（全天）｜Lv.45｜1%<br>连接洞窟 1楼｜草地（夜晚）｜Lv.11｜1%</td>
        </tr>
        <tr>
            <td>481</td>
            <td><img src="https://www.serebii.net/pokemon/art/481.png"></td>
            <td>艾姆利多</td>
            <td>漩涡岛 地下1楼｜草地（全天）｜Lv.45｜1%<br>连接洞窟 地下1楼｜草地（夜晚）｜Lv.11｜1%</td>
        </tr>
        <tr>
            <td>482</td>
            <td><img src="https://www.serebii.net/pokemon/art/482.png"></td>
            <td>亚克诺姆</td>
            <td>漩涡岛 地下2楼｜草地（全天）｜Lv.45｜1%<br>连接洞窟 地下2楼｜草地（夜晚）｜Lv.30｜1%</td>
        </tr>
        <tr>
            <td>483</td>
            <td><img src="https://www.serebii.net/pokemon/art/483.png"></td>
            <td>帝牙卢卡</td>
            <td>33号道路｜草地（夜晚）｜Lv.11｜1%<br>愤怒之湖｜冲浪｜Lv.30–40｜1%</td>
        </tr>
        <tr>
            <td>484</td>
            <td><img src="https://www.serebii.net/pokemon/art/484.png"></td>
            <td>帕路奇亚</td>
            <td>呆呆兽之井 1楼｜草地（夜晚）｜Lv.9｜1%<br>龙穴｜冲浪｜Lv.30–45｜1%</td>
        </tr>
        <tr>
            <td>485</td>
            <td><img src="https://www.serebii.net/pokemon/art/485.png"></td>
            <td>席多蓝恩</td>
            <td>呆呆兽之井 地下2楼｜草地（夜晚）｜Lv.30｜1%<br>白银山（火焰鸟房间）｜草地（全天）｜Lv.75｜1%</td>
        </tr>
        <tr>
            <td>486</td>
            <td><img src="https://www.serebii.net/pokemon/art/486.png"></td>
            <td>雷吉奇卡斯</td>
            <td>冰雪小径 地下3楼｜草地（全天）｜Lv.42｜1%<br>栎树林｜草地（夜晚）｜Lv.9｜1%</td>
        </tr>
        <tr>
            <td>487</td>
            <td><img src="https://www.serebii.net/pokemon/art/487.png"></td>
            <td>骑拉帝纳</td>
            <td>34号道路｜草地（夜晚）｜Lv.14｜1%<br>36号道路｜草地（夜晚）｜Lv.18｜1%<br>华蓝洞窟 1楼｜草地（全天）｜Lv.65｜1%<br>铃铛塔 2楼｜草地（夜晚）｜Lv.40｜1%<br>铃铛塔 3楼｜草地（夜晚）｜Lv.40｜4%<br>铃铛塔 4楼｜草地（夜晚）｜Lv.45｜1%<br>铃铛塔 5楼｜草地（夜晚）｜Lv.45｜4%<br>铃铛塔 6楼｜草地（夜晚）｜Lv.45｜4%<br>铃铛塔 7楼｜草地（夜晚）｜Lv.40｜4%<br>铃铛塔 8楼｜草地（夜晚）｜Lv.44｜4%</td>
        </tr>
        <tr>
            <td>488</td>
            <td><img src="https://www.serebii.net/pokemon/art/488.png"></td>
            <td>克雷色利亚</td>
            <td>37号道路｜草地（夜晚）｜Lv.20｜1%<br>铃铛塔 10楼｜草地（夜晚）｜Lv.47｜1%<br>铃铛塔 2楼｜草地（全天）｜Lv.40｜1%<br>铃铛塔 3楼｜草地（全天）｜Lv.40｜1%<br>铃铛塔 4楼｜草地（全天）｜Lv.45｜1%<br>铃铛塔 5楼｜草地（全天）｜Lv.45｜1%<br>铃铛塔 6楼｜草地（全天）｜Lv.45｜1%<br>铃铛塔 7楼｜草地（全天）｜Lv.40｜1%<br>铃铛塔 8楼｜草地（全天）｜Lv.40｜1%<br>铃铛塔 9楼｜草地（全天）｜Lv.42｜1%</td>
        </tr>
        <tr>
            <td>489</td>
            <td><img src="https://www.serebii.net/pokemon/art/489.png"></td>
            <td>霏欧纳</td>
            <td>吉花市｜冲浪｜Lv.15–40｜1%<br>缘朱市｜冲浪｜Lv.15–40｜1%</td>
        </tr>
        <tr>
            <td>490</td>
            <td><img src="https://www.serebii.net/pokemon/art/490.png"></td>
            <td>玛纳霏</td>
            <td>35号道路｜冲浪｜Lv.31–40｜1%<br>呆呆兽之井 地下2楼｜冲浪｜Lv.30–40｜1%<br>呆呆兽之井 地下2楼｜草地（全天）｜Lv.30｜1%<br>若叶镇｜冲浪｜Lv.15–40｜1%</td>
        </tr>
        <tr>
            <td>491</td>
            <td><img src="https://www.serebii.net/pokemon/art/491.png"></td>
            <td>达克莱伊</td>
            <td>36号道路｜草地（早晨）｜Lv.18｜1%<br>岩山隧道 地下1楼｜草地（夜晚）｜Lv.55｜1%<br>铃铛塔 2楼｜草地（夜晚）｜Lv.40｜4%<br>铃铛塔 3楼｜草地（夜晚）｜Lv.40｜1%<br>铃铛塔 4楼｜草地（夜晚）｜Lv.45｜4%<br>铃铛塔 5楼｜草地（夜晚）｜Lv.45｜1%<br>铃铛塔 6楼｜草地（夜晚）｜Lv.45｜1%<br>铃铛塔 7楼｜草地（夜晚）｜Lv.40｜1%<br>铃铛塔 8楼｜草地（夜晚）｜Lv.43｜1%</td>
        </tr>
        <tr>
            <td>492</td>
            <td><img src="https://www.serebii.net/pokemon/art/492.png"></td>
            <td>谢米</td>
            <td>30号道路｜草地（夜晚）｜Lv.4｜1%<br>常磐森林｜草地（全天）｜Lv.60｜1%<br>自然公园｜草地（早晨/白天）｜Lv.17｜1%</td>
        </tr>
        <tr>
            <td>493</td>
            <td><img src="https://www.serebii.net/pokemon/art/493.png"></td>
            <td>阿尔宙斯</td>
            <td>31号道路｜草地（夜晚）｜Lv.5｜1%<br>白银山 3楼｜草地（全天）｜Lv.76｜1%</td>
        </tr>
    </tbody>
</table>

<script>
function filter(keyword) {
  const rows = document.querySelectorAll("#pokeTable tr");
  const keywords = keyword.split("|");
  rows.forEach(row => {
    const way = row.cells[3].innerText;
    const match = keywords.some(k => way.includes(k));
    row.style.display = keyword === "" || match ? "" : "none";
  });
}
function numfilter(keyword) {
  const rows = document.querySelectorAll("#pokeTable tr");
  const keywords = keyword.split(/[,，/|;；]+/);
  rows.forEach(row => {
    const way = row.cells[0].innerText;
    const match = keywords.some(k => way.includes(k));
    row.style.display = keyword === "" || match ? "" : "none";
  });
}
function real_numfilter(){    
  keyword = document.getElementById("numfilter").value;
  numfilter(keyword);
}
</script>