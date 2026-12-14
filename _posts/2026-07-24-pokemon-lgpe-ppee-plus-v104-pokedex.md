---
layout: post
title: 精灵宝可梦Let's Go！皮卡丘／Let's Go！伊布去皮去伊Peerless Pikachu & Exquisite Eevee PPEE Plus v104图鉴
tags: [宠物小精灵, 口袋妖怪, 神奇宝贝, 宝可梦, 去皮去伊]
date: 2026-07-24 11:17 +0800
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
  .mod1 {
    color: #00008B; 
    font-weight: bold; 
    text-decoration: underline;
  }
</style>

<div>
<input id="numfilter" placeholder="123,456,789" />
<button onclick="real_numfilter()">筛选特定编号</button>
<button onclick="resetFilters()">重置筛选</button>
</div>
<div id="filters">
  <button onclick="filter('')">全部</button>
  <button onclick="filter(' 进化')">等级进化</button>
  <button onclick="filter('之石')">进化石</button>
  <button onclick="filter('通讯进化')">通讯进化</button>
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
  <button onclick="filter('19、20号水道')">19、20号水道</button>
  <button onclick="filter('20号水道')">20号水道</button>
  <button onclick="filter('21号道路')">21号道路</button>
  <button onclick="filter('22号道路')">22号道路</button>
  <button onclick="filter('23号道路')">23号道路</button>
  <button onclick="filter('24号道路')">24号道路</button>
  <button onclick="filter('25号道路')">25号道路</button>
  <button onclick="filter('华蓝市')">华蓝市</button>
  <button onclick="filter('华蓝市中心')">华蓝市中心</button>
  <button onclick="filter('枯叶市')">枯叶市</button>
  <button onclick="filter('枯叶市中心')">枯叶市中心</button>
  <button onclick="filter('金黄市')">金黄市</button>
  <button onclick="filter('金黄市中心')">金黄市中心</button>
  <button onclick="filter('金黄市武斗馆')">金黄市武斗馆</button>
  <button onclick="filter('玉虹市')">玉虹市</button>
  <button onclick="filter('玉虹市中心')">玉虹市中心</button>
  <button onclick="filter('紫苑镇中心')">紫苑镇中心</button>
  <button onclick="filter('红莲镇')">红莲镇</button>
  <button onclick="filter('红莲镇中心')">红莲镇中心</button>
  <button onclick="filter('浅红市中心')">浅红市中心</button>
  <button onclick="filter('石英高原中心')">石英高原中心</button>
  <button onclick="filter('常青森林')">常青森林</button>
  <button onclick="filter('地鼠洞穴')">地鼠洞穴</button>
  <button onclick="filter('月见山')">月见山</button>
  <button onclick="filter('华蓝洞窟')">华蓝洞窟</button>
  <button onclick="filter('岩山隧道')">岩山隧道</button>
  <button onclick="filter('宝可梦之塔')">宝可梦之塔</button>
  <button onclick="filter('双子岛')">双子岛</button>
  <button onclick="filter('冠军之路')">冠军之路</button>
  <button onclick="filter('无人发电厂')">无人发电厂</button>
  <button onclick="filter('宝可梦之家')">宝可梦之家</button>
  <button onclick="filter('西尔佛公司')">西尔佛公司</button>
  <button onclick="filter('红莲镇化石研究所')">红莲镇化石研究所</button>
  <button onclick="filter('深灰市博物馆')">深灰市博物馆</button>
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
            <td>1号道路｜野外遭遇｜Lv.2–4｜2%<br>常磐森林｜野外遭遇｜Lv.4–7｜稀有出现<br>华蓝市｜礼物｜Lv.15</td>
        </tr>
        <tr>
            <td>2</td>
            <td><img src="https://www.serebii.net/pokemon/art/002.png"></td>
            <td>妙蛙草</td>
            <td>17号道路｜野外遭遇｜Lv.45–48｜2%</td>
        </tr>
        <tr>
            <td>3</td>
            <td><img src="https://www.serebii.net/pokemon/art/003.png"></td>
            <td>妙蛙花</td>
            <td>23号道路｜野外遭遇｜Lv.60–63｜5%</td>
        </tr>
        <tr>
            <td>4</td>
            <td><img src="https://www.serebii.net/pokemon/art/004.png"></td>
            <td>小火龙</td>
            <td>1号道路｜野外遭遇｜Lv.2–4｜2%<br>3号道路｜野外遭遇｜Lv.7–10｜稀有出现<br>4号道路（东）｜野外遭遇｜Lv.10–13｜稀有出现<br>24号道路｜礼物｜Lv.15<br>岩山隧道（1楼）｜野外遭遇｜Lv.25–28｜稀有出现<br>岩山隧道（地下1楼）｜野外遭遇｜Lv.25–28｜稀有出现</td>
        </tr>
        <tr>
            <td>5</td>
            <td><img src="https://www.serebii.net/pokemon/art/005.png"></td>
            <td>火恐龙</td>
            <td>17号道路｜野外遭遇｜Lv.45–48｜2%</td>
        </tr>
        <tr>
            <td>6</td>
            <td><img src="https://www.serebii.net/pokemon/art/006.png"></td>
            <td>喷火龙</td>
            <td>1号道路｜空中遭遇｜Lv.70–73｜稀有出现<br>22号道路｜空中遭遇｜Lv.70–73｜稀有出现<br>2号道路（南）｜空中遭遇｜Lv.70–73｜稀有出现<br>2号道路（北）｜空中遭遇｜Lv.70–73｜稀有出现<br>3号道路｜空中遭遇｜Lv.70–73｜稀有出现<br>4号道路（西）｜空中遭遇｜Lv.70–73｜稀有出现<br>4号道路（东）｜空中遭遇｜Lv.70–73｜稀有出现<br>24号道路｜空中遭遇｜Lv.70–73｜稀有出现<br>25号道路｜空中遭遇｜Lv.70–73｜稀有出现<br>6号道路｜空中遭遇｜Lv.70–73｜稀有出现<br>11号道路｜空中遭遇｜Lv.70–73｜稀有出现<br>9号道路｜空中遭遇｜Lv.70–73｜稀有出现<br>10号道路（北）｜空中遭遇｜Lv.70–73｜稀有出现<br>10号道路（南）｜空中遭遇｜Lv.70–73｜稀有出现<br>8号道路｜空中遭遇｜Lv.70–73｜稀有出现<br>7号道路｜空中遭遇｜Lv.70–73｜稀有出现<br>12号道路（南）｜空中遭遇｜Lv.70–73｜稀有出现<br>13号道路｜空中遭遇｜Lv.70–73｜稀有出现<br>14号道路｜空中遭遇｜Lv.70–73｜稀有出现<br>15号道路｜空中遭遇｜Lv.70–73｜稀有出现<br>18号道路｜空中遭遇｜Lv.70–73｜稀有出现<br>17号道路｜空中遭遇｜Lv.70–73｜稀有出现<br>16号道路｜空中遭遇｜Lv.70–73｜稀有出现<br>19号道路｜空中遭遇｜Lv.70–73｜稀有出现<br>20号道路（东）｜空中遭遇｜Lv.70–73｜稀有出现<br>20号道路（西）｜空中遭遇｜Lv.70–73｜稀有出现<br>21号道路｜空中遭遇｜Lv.70–73｜稀有出现<br>23号道路｜野外遭遇｜Lv.60–63｜5%<br>23号道路｜空中遭遇｜Lv.70–73｜9%<br>23号道路｜空中遭遇｜Lv.70–73｜稀有出现</td>
        </tr>
        <tr>
            <td>7</td>
            <td><img src="https://www.serebii.net/pokemon/art/007.png"></td>
            <td>杰尼龟</td>
            <td>1号道路｜野外遭遇｜Lv.2–4｜2%<br>24号道路｜野外遭遇｜Lv.12–15｜稀有出现<br>25号道路｜野外遭遇｜Lv.13–16｜稀有出现<br>枯叶市｜礼物｜Lv.15<br>双子岛（1楼）｜野外遭遇｜Lv.51–54｜稀有出现<br>双子岛（地下1楼）｜野外遭遇｜Lv.51–54｜稀有出现<br>双子岛（地下2楼）｜野外遭遇｜Lv.51–54｜稀有出现<br>双子岛（地下3楼）｜野外遭遇｜Lv.51–54｜稀有出现<br>双子岛（地下4楼）｜野外遭遇｜Lv.51–54｜稀有出现</td>
        </tr>
        <tr>
            <td>8</td>
            <td><img src="https://www.serebii.net/pokemon/art/008.png"></td>
            <td>卡咪龟</td>
            <td>17号道路｜野外遭遇｜Lv.45–48｜2%</td>
        </tr>
        <tr>
            <td>9</td>
            <td><img src="https://www.serebii.net/pokemon/art/009.png"></td>
            <td>水箭龟</td>
            <td>23号道路｜野外遭遇｜Lv.60–63｜5%</td>
        </tr>
        <tr>
            <td>10</td>
            <td><img src="https://www.serebii.net/pokemon/art/010.png"></td>
            <td>绿毛虫</td>
            <td>1号道路｜野外遭遇｜Lv.2–4｜9%<br>2号道路（南）｜野外遭遇｜Lv.3–6｜14%<br>常磐森林｜野外遭遇｜Lv.4–7｜20%<br>2号道路（北）｜野外遭遇｜Lv.5–8｜14%</td>
        </tr>
        <tr>
            <td>11</td>
            <td><img src="https://www.serebii.net/pokemon/art/011.png"></td>
            <td>铁甲蛹</td>
            <td>常磐森林｜野外遭遇｜Lv.4–7｜15%<br>24号道路｜野外遭遇｜Lv.12–15｜10%</td>
        </tr>
        <tr>
            <td>12</td>
            <td><img src="https://www.serebii.net/pokemon/art/012.png"></td>
            <td>巴大蝶</td>
            <td>2号道路（南）｜空中遭遇｜Lv.70–73｜60%<br>常磐森林｜野外遭遇｜Lv.4–7｜5%<br>2号道路（北）｜空中遭遇｜Lv.70–73｜30%<br>24号道路｜野外遭遇｜Lv.12–15｜5%<br>24号道路｜空中遭遇｜Lv.70–73｜30%<br>25号道路｜空中遭遇｜Lv.70–73｜60%</td>
        </tr>
        <tr>
            <td>13</td>
            <td><img src="https://www.serebii.net/pokemon/art/013.png"></td>
            <td>独角虫</td>
            <td>1号道路｜野外遭遇｜Lv.2–4｜9%<br>2号道路（南）｜野外遭遇｜Lv.3–6｜14%<br>常磐森林｜野外遭遇｜Lv.4–7｜20%<br>2号道路（北）｜野外遭遇｜Lv.5–8｜14%</td>
        </tr>
        <tr>
            <td>14</td>
            <td><img src="https://www.serebii.net/pokemon/art/014.png"></td>
            <td>铁壳蛹</td>
            <td>常磐森林｜野外遭遇｜Lv.4–7｜15%<br>24号道路｜野外遭遇｜Lv.12–15｜10%</td>
        </tr>
        <tr>
            <td>15</td>
            <td><img src="https://www.serebii.net/pokemon/art/015.png"></td>
            <td>大针蜂</td>
            <td>2号道路（南）｜空中遭遇｜Lv.70–73｜30%<br>常磐森林｜野外遭遇｜Lv.4–7｜5%<br>2号道路（北）｜空中遭遇｜Lv.70–73｜60%<br>24号道路｜野外遭遇｜Lv.12–15｜5%<br>24号道路｜空中遭遇｜Lv.70–73｜60%<br>25号道路｜空中遭遇｜Lv.70–73｜30%</td>
        </tr>
        <tr>
            <td>16</td>
            <td><img src="https://www.serebii.net/pokemon/art/016.png"></td>
            <td>波波</td>
            <td>1号道路｜野外遭遇｜Lv.2–4｜20%<br>1号道路｜空中遭遇｜Lv.70–73｜60%<br>2号道路（南）｜野外遭遇｜Lv.3–6｜20%<br>2号道路（北）｜野外遭遇｜Lv.5–8｜20%<br>3号道路｜野外遭遇｜Lv.7–10｜15%<br>24号道路｜野外遭遇｜Lv.12–15｜20%<br>5号道路｜野外遭遇｜Lv.16–19｜20%<br>5号道路｜空中遭遇｜Lv.70–73｜60%<br>6号道路｜空中遭遇｜Lv.70–73｜60%</td>
        </tr>
        <tr>
            <td>17</td>
            <td><img src="https://www.serebii.net/pokemon/art/017.png"></td>
            <td>比比鸟</td>
            <td>1号道路｜空中遭遇｜Lv.70–73｜30%<br>常磐森林｜野外遭遇｜Lv.4–7｜5%<br>24号道路｜野外遭遇｜Lv.12–15｜5%<br>5号道路｜野外遭遇｜Lv.16–19｜4%<br>5号道路｜空中遭遇｜Lv.70–73｜30%<br>6号道路｜空中遭遇｜Lv.70–73｜30%<br>11号道路｜野外遭遇｜Lv.20–23｜5%<br>8号道路｜野外遭遇｜Lv.29–32｜10%<br>12号道路（南）｜野外遭遇｜Lv.38–41｜20%<br>13号道路｜野外遭遇｜Lv.39–42｜20%<br>18号道路｜野外遭遇｜Lv.44–47｜15%<br>16号道路｜野外遭遇｜Lv.46–49｜15%</td>
        </tr>
        <tr>
            <td>18</td>
            <td><img src="https://www.serebii.net/pokemon/art/018.png"></td>
            <td>大比鸟</td>
            <td>1号道路｜空中遭遇｜Lv.70–73｜10%<br>5号道路｜空中遭遇｜Lv.70–73｜10%<br>6号道路｜空中遭遇｜Lv.70–73｜10%<br>16号道路｜野外遭遇｜Lv.46–49｜10%<br>19号道路｜空中遭遇｜Lv.70–73｜60%<br>21号道路｜野外遭遇｜Lv.57–60｜15%<br>21号道路｜空中遭遇｜Lv.70–73｜60%</td>
        </tr>
        <tr>
            <td>19</td>
            <td><img src="https://www.serebii.net/pokemon/art/019.png"></td>
            <td>小拉达</td>
            <td>1号道路｜野外遭遇｜Lv.2–4｜20%<br>22号道路｜野外遭遇｜Lv.2–5｜20%<br>2号道路（南）｜野外遭遇｜Lv.3–6｜20%<br>2号道路（北）｜野外遭遇｜Lv.5–8｜20%<br>3号道路｜野外遭遇｜Lv.7–10｜15%<br>4号道路（东）｜野外遭遇｜Lv.10–13｜20%<br>6号道路｜野外遭遇｜Lv.17–20｜20%</td>
        </tr>
        <tr>
            <td>19</td>
            <td><img src="https://www.serebii.net/pokemon/art/019-a.png"></td>
            <td>小拉达（阿罗拉的样子）</td>
            <td>华蓝市｜交换｜Lv.15｜用小拉达交换得到</td>
        </tr>
        <tr>
            <td>20</td>
            <td><img src="https://www.serebii.net/pokemon/art/020.png"></td>
            <td>拉达</td>
            <td>4号道路（东）｜野外遭遇｜Lv.10–13｜2%<br>6号道路｜野外遭遇｜Lv.17–20｜2%<br>11号道路｜野外遭遇｜Lv.20–23｜5%<br>9号道路｜野外遭遇｜Lv.23–26｜9%<br>10号道路（北）｜野外遭遇｜Lv.24–27｜10%<br>8号道路｜野外遭遇｜Lv.29–32｜10%<br>宝可梦塔（3楼）｜野外遭遇｜Lv.34–37｜10%<br>宝可梦塔（4楼）｜野外遭遇｜Lv.34–37｜10%<br>宝可梦塔（5楼）｜野外遭遇｜Lv.34–37｜10%<br>宝可梦塔（6楼）｜野外遭遇｜Lv.34–37｜10%<br>18号道路｜野外遭遇｜Lv.44–47｜15%<br>16号道路｜野外遭遇｜Lv.46–49｜15%<br>无人发电厂｜野外遭遇｜Lv.53–56｜10%<br>宝可梦屋（1楼）｜野外遭遇｜Lv.54–57｜20%<br>宝可梦屋（2楼）｜野外遭遇｜Lv.54–57｜20%<br>宝可梦屋（3楼）｜野外遭遇｜Lv.54–57｜15%<br>宝可梦屋（地下1楼）｜野外遭遇｜Lv.54–57｜14%<br>21号道路｜野外遭遇｜Lv.57–60｜15%</td>
        </tr>
        <tr>
            <td>21</td>
            <td><img src="https://www.serebii.net/pokemon/art/021.png"></td>
            <td>烈雀</td>
            <td>1号道路｜野外遭遇｜Lv.2–4｜8%<br>22号道路｜野外遭遇｜Lv.2–5｜20%<br>22号道路｜空中遭遇｜Lv.70–73｜60%<br>3号道路｜野外遭遇｜Lv.7–10｜20%<br>3号道路｜空中遭遇｜Lv.70–73｜60%<br>4号道路（东）｜野外遭遇｜Lv.10–13｜15%<br>11号道路｜野外遭遇｜Lv.20–23｜20%<br>9号道路｜空中遭遇｜Lv.70–73｜60%</td>
        </tr>
        <tr>
            <td>22</td>
            <td><img src="https://www.serebii.net/pokemon/art/022.png"></td>
            <td>大嘴雀</td>
            <td>22号道路｜空中遭遇｜Lv.70–73｜40%<br>3号道路｜空中遭遇｜Lv.70–73｜40%<br>9号道路｜野外遭遇｜Lv.23–26｜9%<br>9号道路｜空中遭遇｜Lv.70–73｜40%<br>10号道路（北）｜野外遭遇｜Lv.24–27｜10%<br>7号道路｜野外遭遇｜Lv.30–33｜10%<br>18号道路｜野外遭遇｜Lv.44–47｜15%<br>16号道路｜野外遭遇｜Lv.46–49｜15%<br>20号道路（东）｜空中遭遇｜Lv.70–73｜60%<br>20号道路（西）｜空中遭遇｜Lv.70–73｜60%<br>21号道路｜野外遭遇｜Lv.57–60｜15%<br>23号道路｜空中遭遇｜Lv.70–73｜60%</td>
        </tr>
        <tr>
            <td>23</td>
            <td><img src="https://www.serebii.net/pokemon/art/023.png"></td>
            <td>阿柏蛇</td>
            <td>3号道路｜野外遭遇｜Lv.7–10｜10%<br>4号道路（东）｜野外遭遇｜Lv.10–13｜10%<br>11号道路｜野外遭遇｜Lv.20–23｜15%<br>9号道路｜野外遭遇｜Lv.23–26｜14%</td>
        </tr>
        <tr>
            <td>24</td>
            <td><img src="https://www.serebii.net/pokemon/art/024.png"></td>
            <td>阿柏怪</td>
            <td>4号道路（东）｜野外遭遇｜Lv.10–13｜2%<br>10号道路（北）｜野外遭遇｜Lv.24–27｜5%<br>8号道路｜野外遭遇｜Lv.29–32｜10%<br>23号道路｜野外遭遇｜Lv.60–63｜15%<br>华蓝洞窟（1楼）｜野外遭遇｜Lv.72–75｜10%</td>
        </tr>
        <tr>
            <td>25</td>
            <td><img src="https://www.serebii.net/pokemon/art/025.png"></td>
            <td>皮卡丘</td>
            <td>真新镇｜礼物｜Lv.5｜《Let's Go! 皮卡丘》初始伙伴<br>2号道路（南）｜野外遭遇｜Lv.3–6｜2%<br>常磐森林｜野外遭遇｜Lv.4–7｜9%<br>2号道路（北）｜野外遭遇｜Lv.5–8｜2%</td>
        </tr>
        <tr>
            <td>26</td>
            <td><img src="https://www.serebii.net/pokemon/art/026.png"></td>
            <td>雷丘</td>
            <td>无人发电厂｜野外遭遇｜Lv.53–56｜5%<br>华蓝洞窟（1楼）｜野外遭遇｜Lv.72–75｜10%</td>
        </tr>
        <tr>
            <td>27</td>
            <td><img src="https://www.serebii.net/pokemon/art/027.png"></td>
            <td>穿山鼠</td>
            <td>3号道路｜野外遭遇｜Lv.7–10｜10%<br>月见山（1楼）｜野外遭遇｜Lv.9–12｜10%<br>4号道路（东）｜野外遭遇｜Lv.10–13｜10%<br>11号道路｜野外遭遇｜Lv.20–23｜15%<br>9号道路｜野外遭遇｜Lv.23–26｜14%</td>
        </tr>
        <tr>
            <td>27</td>
            <td><img src="https://www.serebii.net/pokemon/art/027-a.png"></td>
            <td>穿山鼠（阿罗拉的样子）</td>
            <td>金黄市｜交换｜Lv.40｜用穿山鼠交换得到</td>
        </tr>
        <tr>
            <td>28</td>
            <td><img src="https://www.serebii.net/pokemon/art/028.png"></td>
            <td>穿山王</td>
            <td>月见山（1楼）｜野外遭遇｜Lv.9–12｜2%<br>10号道路（北）｜野外遭遇｜Lv.24–27｜5%<br>8号道路｜野外遭遇｜Lv.29–32｜10%<br>23号道路｜野外遭遇｜Lv.60–63｜15%<br>华蓝洞窟（1楼）｜野外遭遇｜Lv.72–75｜10%</td>
        </tr>
        <tr>
            <td>29</td>
            <td><img src="https://www.serebii.net/pokemon/art/029.png"></td>
            <td>尼多兰</td>
            <td>22号道路｜野外遭遇｜Lv.2–5｜14%<br>2号道路（南）｜野外遭遇｜Lv.3–6｜6%<br>2号道路（北）｜野外遭遇｜Lv.5–8｜5%<br>3号道路｜野外遭遇｜Lv.7–10｜5%</td>
        </tr>
        <tr>
            <td>30</td>
            <td><img src="https://www.serebii.net/pokemon/art/030.png"></td>
            <td>尼多娜</td>
            <td>9号道路｜野外遭遇｜Lv.23–26｜10%<br>14号道路｜野外遭遇｜Lv.40–43｜10%</td>
        </tr>
        <tr>
            <td>31</td>
            <td><img src="https://www.serebii.net/pokemon/art/031.png"></td>
            <td>尼多后</td>
            <td>23号道路｜野外遭遇｜Lv.60–63｜10%</td>
        </tr>
        <tr>
            <td>32</td>
            <td><img src="https://www.serebii.net/pokemon/art/032.png"></td>
            <td>尼多朗</td>
            <td>22号道路｜野外遭遇｜Lv.2–5｜14%<br>2号道路（南）｜野外遭遇｜Lv.3–6｜6%<br>2号道路（北）｜野外遭遇｜Lv.5–8｜5%<br>3号道路｜野外遭遇｜Lv.7–10｜5%</td>
        </tr>
        <tr>
            <td>33</td>
            <td><img src="https://www.serebii.net/pokemon/art/033.png"></td>
            <td>尼多力诺</td>
            <td>9号道路｜野外遭遇｜Lv.23–26｜10%<br>14号道路｜野外遭遇｜Lv.40–43｜10%</td>
        </tr>
        <tr>
            <td>34</td>
            <td><img src="https://www.serebii.net/pokemon/art/034.png"></td>
            <td>尼多王</td>
            <td>23号道路｜野外遭遇｜Lv.60–63｜10%</td>
        </tr>
        <tr>
            <td>35</td>
            <td><img src="https://www.serebii.net/pokemon/art/035.png"></td>
            <td>皮皮</td>
            <td>3号道路｜野外遭遇｜Lv.7–10｜5%<br>月见山（1楼）｜野外遭遇｜Lv.9–12｜5%<br>月见山（地下1楼）｜野外遭遇｜Lv.9–12｜5%<br>月见山（地下2楼）｜野外遭遇｜Lv.9–12｜14%</td>
        </tr>
        <tr>
            <td>36</td>
            <td><img src="https://www.serebii.net/pokemon/art/036.png"></td>
            <td>皮可西</td>
            <td>月见山（地下2楼）｜野外遭遇｜Lv.9–12｜5%</td>
        </tr>
        <tr>
            <td>37</td>
            <td><img src="https://www.serebii.net/pokemon/art/037.png"></td>
            <td>六尾</td>
            <td>5号道路｜野外遭遇｜Lv.16–19｜5%<br>8号道路｜野外遭遇｜Lv.29–32｜15%</td>
        </tr>
        <tr>
            <td>37</td>
            <td><img src="https://www.serebii.net/pokemon/art/037-a.png"></td>
            <td>六尾（阿罗拉的样子）</td>
            <td>玉虹市｜交换｜Lv.35｜用六尾交换得到</td>
        </tr>
        <tr>
            <td>38</td>
            <td><img src="https://www.serebii.net/pokemon/art/038.png"></td>
            <td>九尾</td>
            <td>8号道路｜野外遭遇｜Lv.29–32｜5%<br>7号道路｜野外遭遇｜Lv.30–33｜5%<br>宝可梦塔（6楼）｜野外遭遇｜Lv.34–37｜5%<br>宝可梦屋（1楼）｜野外遭遇｜Lv.54–57｜10%<br>宝可梦屋（2楼）｜野外遭遇｜Lv.54–57｜10%<br>宝可梦屋（3楼）｜野外遭遇｜Lv.54–57｜10%</td>
        </tr>
        <tr>
            <td>39</td>
            <td><img src="https://www.serebii.net/pokemon/art/039.png"></td>
            <td>胖丁</td>
            <td>3号道路｜野外遭遇｜Lv.7–10｜5%<br>4号道路（东）｜野外遭遇｜Lv.10–13｜8%<br>5号道路｜野外遭遇｜Lv.16–19｜9%<br>6号道路｜野外遭遇｜Lv.17–20｜14%</td>
        </tr>
        <tr>
            <td>40</td>
            <td><img src="https://www.serebii.net/pokemon/art/040.png"></td>
            <td>胖可丁</td>
            <td>8号道路｜野外遭遇｜Lv.29–32｜10%<br>7号道路｜野外遭遇｜Lv.30–33｜10%<br>华蓝洞窟（2楼）｜野外遭遇｜Lv.72–75｜10%</td>
        </tr>
        <tr>
            <td>41</td>
            <td><img src="https://www.serebii.net/pokemon/art/041.png"></td>
            <td>超音蝠</td>
            <td>4号道路（西）｜空中遭遇｜Lv.70–73｜60%<br>月见山（1楼）｜野外遭遇｜Lv.9–12｜34%<br>月见山（地下1楼）｜野外遭遇｜Lv.9–12｜24%<br>月见山（地下2楼）｜野外遭遇｜Lv.9–12｜24%<br>4号道路（东）｜野外遭遇｜Lv.10–13｜15%<br>4号道路（东）｜空中遭遇｜Lv.70–73｜60%<br>地鼠洞穴｜野外遭遇｜Lv.19–22｜20%<br>岩山隧道（1楼）｜野外遭遇｜Lv.25–28｜20%<br>岩山隧道（地下1楼）｜野外遭遇｜Lv.25–28｜20%</td>
        </tr>
        <tr>
            <td>42</td>
            <td><img src="https://www.serebii.net/pokemon/art/042.png"></td>
            <td>大嘴蝠</td>
            <td>4号道路（西）｜空中遭遇｜Lv.70–73｜40%<br>4号道路（东）｜空中遭遇｜Lv.70–73｜40%<br>岩山隧道（1楼）｜野外遭遇｜Lv.25–28｜5%<br>岩山隧道（地下1楼）｜野外遭遇｜Lv.25–28｜5%<br>宝可梦塔（3楼）｜野外遭遇｜Lv.34–37｜10%<br>宝可梦塔（4楼）｜野外遭遇｜Lv.34–37｜10%<br>宝可梦塔（5楼）｜野外遭遇｜Lv.34–37｜10%<br>宝可梦塔（6楼）｜野外遭遇｜Lv.34–37｜10%<br>15号道路｜空中遭遇｜Lv.70–73｜60%<br>18号道路｜空中遭遇｜Lv.70–73｜60%<br>双子岛（1楼）｜野外遭遇｜Lv.51–54｜15%<br>双子岛（地下1楼）｜野外遭遇｜Lv.51–54｜15%<br>双子岛（地下2楼）｜野外遭遇｜Lv.51–54｜15%<br>双子岛（地下3楼）｜野外遭遇｜Lv.51–54｜15%<br>双子岛（地下4楼）｜野外遭遇｜Lv.51–54｜20%<br>无人发电厂｜野外遭遇｜Lv.53–56｜10%<br>宝可梦屋（1楼）｜野外遭遇｜Lv.54–57｜20%<br>宝可梦屋（2楼）｜野外遭遇｜Lv.54–57｜20%<br>宝可梦屋（3楼）｜野外遭遇｜Lv.54–57｜15%<br>宝可梦屋（地下1楼）｜野外遭遇｜Lv.54–57｜14%<br>冠军之路（1楼）｜野外遭遇｜Lv.61–64｜15%<br>冠军之路（2楼）｜野外遭遇｜Lv.61–64｜15%<br>冠军之路（3楼）｜野外遭遇｜Lv.61–64｜10%<br>华蓝洞窟（1楼）｜野外遭遇｜Lv.72–75｜10%</td>
        </tr>
        <tr>
            <td>43</td>
            <td><img src="https://www.serebii.net/pokemon/art/043.png"></td>
            <td>走路草</td>
            <td>1号道路｜野外遭遇｜Lv.2–4｜14%<br>2号道路（南）｜野外遭遇｜Lv.3–6｜9%<br>2号道路（北）｜野外遭遇｜Lv.5–8｜9%<br>25号道路｜野外遭遇｜Lv.13–16｜8%<br>5号道路｜野外遭遇｜Lv.16–19｜14%</td>
        </tr>
        <tr>
            <td>44</td>
            <td><img src="https://www.serebii.net/pokemon/art/044.png"></td>
            <td>臭臭花</td>
            <td>25号道路｜野外遭遇｜Lv.13–16｜2%<br>7号道路｜野外遭遇｜Lv.30–33｜20%<br>12号道路（南）｜野外遭遇｜Lv.38–41｜14%<br>13号道路｜野外遭遇｜Lv.39–42｜15%<br>14号道路｜野外遭遇｜Lv.40–43｜20%</td>
        </tr>
        <tr>
            <td>45</td>
            <td><img src="https://www.serebii.net/pokemon/art/045.png"></td>
            <td>霸王花</td>
            <td>21号道路｜野外遭遇｜Lv.57–60｜10%<br>华蓝洞窟（1楼）｜野外遭遇｜Lv.72–75｜10%</td>
        </tr>
        <tr>
            <td>46</td>
            <td><img src="https://www.serebii.net/pokemon/art/046.png"></td>
            <td>派拉斯</td>
            <td>月见山（1楼）｜野外遭遇｜Lv.9–12｜10%<br>月见山（地下1楼）｜野外遭遇｜Lv.9–12｜40%<br>月见山（地下2楼）｜野外遭遇｜Lv.9–12｜15%</td>
        </tr>
        <tr>
            <td>47</td>
            <td><img src="https://www.serebii.net/pokemon/art/047.png"></td>
            <td>派拉斯特</td>
            <td>月见山（地下1楼）｜野外遭遇｜Lv.9–12｜2%<br>15号道路｜野外遭遇｜Lv.41–44｜15%<br>21号道路｜野外遭遇｜Lv.57–60｜10%<br>华蓝洞窟（1楼）｜野外遭遇｜Lv.72–75｜10%</td>
        </tr>
        <tr>
            <td>48</td>
            <td><img src="https://www.serebii.net/pokemon/art/048.png"></td>
            <td>毛球</td>
            <td>24号道路｜野外遭遇｜Lv.12–15｜15%<br>9号道路｜野外遭遇｜Lv.23–26｜15%</td>
        </tr>
        <tr>
            <td>49</td>
            <td><img src="https://www.serebii.net/pokemon/art/049.png"></td>
            <td>摩鲁蛾</td>
            <td>24号道路｜空中遭遇｜Lv.70–73｜10%<br>25号道路｜空中遭遇｜Lv.70–73｜10%<br>9号道路｜野外遭遇｜Lv.23–26｜2%<br>12号道路（南）｜野外遭遇｜Lv.38–41｜10%<br>13号道路｜野外遭遇｜Lv.39–42｜14%<br>13号道路｜空中遭遇｜Lv.70–73｜30%<br>14号道路｜野外遭遇｜Lv.40–43｜15%<br>14号道路｜空中遭遇｜Lv.70–73｜30%<br>15号道路｜野外遭遇｜Lv.41–44｜15%<br>15号道路｜空中遭遇｜Lv.70–73｜30%<br>18号道路｜空中遭遇｜Lv.70–73｜30%<br>冠军之路（3楼）｜野外遭遇｜Lv.61–64｜10%<br>华蓝洞窟（1楼）｜野外遭遇｜Lv.72–75｜10%</td>
        </tr>
        <tr>
            <td>50</td>
            <td><img src="https://www.serebii.net/pokemon/art/050.png"></td>
            <td>地鼠</td>
            <td>地鼠洞穴｜野外遭遇｜Lv.19–22｜30%</td>
        </tr>
        <tr>
            <td>50</td>
            <td><img src="https://www.serebii.net/pokemon/art/050-a.png"></td>
            <td>地鼠（阿罗拉的样子）</td>
            <td>紫苑镇｜交换｜Lv.30｜用地鼠交换得到</td>
        </tr>
        <tr>
            <td>51</td>
            <td><img src="https://www.serebii.net/pokemon/art/051.png"></td>
            <td>三地鼠</td>
            <td>地鼠洞穴｜野外遭遇｜Lv.19–22｜5%</td>
        </tr>
        <tr>
            <td>52</td>
            <td><img src="https://www.serebii.net/pokemon/art/052.png"></td>
            <td>喵喵</td>
            <td>24号道路｜野外遭遇｜Lv.12–15｜14%<br>25号道路｜野外遭遇｜Lv.13–16｜14%<br>5号道路｜野外遭遇｜Lv.16–19｜10%<br>6号道路｜野外遭遇｜Lv.17–20｜15%<br>11号道路｜野外遭遇｜Lv.20–23｜10%</td>
        </tr>
        <tr>
            <td>52</td>
            <td><img src="https://www.serebii.net/pokemon/art/052-a.png"></td>
            <td>喵喵（阿罗拉的样子）</td>
            <td>浅红市｜交换｜Lv.45｜用喵喵交换得到</td>
        </tr>
        <tr>
            <td>53</td>
            <td><img src="https://www.serebii.net/pokemon/art/053.png"></td>
            <td>猫老大</td>
            <td>枯叶市｜礼物｜Lv.20<br>7号道路｜野外遭遇｜Lv.30–33｜5%<br>华蓝洞窟（1楼）｜野外遭遇｜Lv.72–75｜10%</td>
        </tr>
        <tr>
            <td>54</td>
            <td><img src="https://www.serebii.net/pokemon/art/054.png"></td>
            <td>可达鸭</td>
            <td>4号道路（东）｜野外遭遇｜Lv.10–13｜8%<br>25号道路｜野外遭遇｜Lv.13–16｜15%<br>6号道路｜野外遭遇｜Lv.17–20｜10%<br>17号道路｜野外遭遇｜Lv.45–48｜20%</td>
        </tr>
        <tr>
            <td>55</td>
            <td><img src="https://www.serebii.net/pokemon/art/055.png"></td>
            <td>哥达鸭</td>
            <td>12号道路（南）｜野外遭遇｜Lv.38–41｜5%<br>17号道路｜野外遭遇｜Lv.45–48｜5%<br>双子岛（1楼）｜野外遭遇｜Lv.51–54｜10%<br>双子岛（地下1楼）｜野外遭遇｜Lv.51–54｜10%<br>双子岛（地下2楼）｜野外遭遇｜Lv.51–54｜10%<br>双子岛（地下3楼）｜野外遭遇｜Lv.51–54｜10%<br>双子岛（地下4楼）｜野外遭遇｜Lv.51–54｜10%<br>华蓝洞窟（地下1楼）｜野外遭遇｜Lv.72–75｜10%</td>
        </tr>
        <tr>
            <td>56</td>
            <td><img src="https://www.serebii.net/pokemon/art/056.png"></td>
            <td>猴怪</td>
            <td>22号道路｜野外遭遇｜Lv.2–5｜9%<br>3号道路｜野外遭遇｜Lv.7–10｜10%<br>4号道路（东）｜野外遭遇｜Lv.10–13｜10%<br>5号道路｜野外遭遇｜Lv.16–19｜9%<br>6号道路｜野外遭遇｜Lv.17–20｜14%<br>9号道路｜野外遭遇｜Lv.23–26｜15%<br>岩山隧道（1楼）｜野外遭遇｜Lv.25–28｜10%</td>
        </tr>
        <tr>
            <td>57</td>
            <td><img src="https://www.serebii.net/pokemon/art/057.png"></td>
            <td>火暴猴</td>
            <td>9号道路｜野外遭遇｜Lv.23–26｜2%<br>7号道路｜野外遭遇｜Lv.30–33｜10%<br>23号道路｜野外遭遇｜Lv.60–63｜15%<br>华蓝洞窟（1楼）｜野外遭遇｜Lv.72–75｜10%</td>
        </tr>
        <tr>
            <td>58</td>
            <td><img src="https://www.serebii.net/pokemon/art/058.png"></td>
            <td>卡蒂狗</td>
            <td>5号道路｜野外遭遇｜Lv.16–19｜5%<br>8号道路｜野外遭遇｜Lv.29–32｜15%</td>
        </tr>
        <tr>
            <td>59</td>
            <td><img src="https://www.serebii.net/pokemon/art/059.png"></td>
            <td>风速狗</td>
            <td>枯叶市｜礼物｜Lv.20<br>8号道路｜野外遭遇｜Lv.29–32｜5%<br>7号道路｜野外遭遇｜Lv.30–33｜5%<br>宝可梦屋（1楼）｜野外遭遇｜Lv.54–57｜10%<br>宝可梦屋（2楼）｜野外遭遇｜Lv.54–57｜10%<br>宝可梦屋（3楼）｜野外遭遇｜Lv.54–57｜10%</td>
        </tr>
        <tr>
            <td>60</td>
            <td><img src="https://www.serebii.net/pokemon/art/060.png"></td>
            <td>蚊香蝌蚪</td>
            <td>22号道路｜野外遭遇｜Lv.2–5｜9%<br>25号道路｜野外遭遇｜Lv.13–16｜15%</td>
        </tr>
        <tr>
            <td>61</td>
            <td><img src="https://www.serebii.net/pokemon/art/061.png"></td>
            <td>蚊香君</td>
            <td>25号道路｜野外遭遇｜Lv.13–16｜2%<br>双子岛（1楼）｜野外遭遇｜Lv.51–54｜20%<br>双子岛（地下1楼）｜野外遭遇｜Lv.51–54｜20%<br>双子岛（地下2楼）｜野外遭遇｜Lv.51–54｜20%<br>双子岛（地下3楼）｜野外遭遇｜Lv.51–54｜20%<br>双子岛（地下4楼）｜野外遭遇｜Lv.51–54｜20%</td>
        </tr>
        <tr>
            <td>62</td>
            <td><img src="https://www.serebii.net/pokemon/art/062.png"></td>
            <td>蚊香泳士</td>
            <td>双子岛（1楼）｜野外遭遇｜Lv.51–54｜5%<br>双子岛（地下1楼）｜野外遭遇｜Lv.51–54｜5%<br>双子岛（地下2楼）｜野外遭遇｜Lv.51–54｜5%<br>双子岛（地下3楼）｜野外遭遇｜Lv.51–54｜5%<br>双子岛（地下4楼）｜野外遭遇｜Lv.51–54｜5%<br>23号道路｜野外遭遇｜Lv.60–63｜15%<br>华蓝洞窟（地下1楼）｜野外遭遇｜Lv.72–75｜10%</td>
        </tr>
        <tr>
            <td>63</td>
            <td><img src="https://www.serebii.net/pokemon/art/063.png"></td>
            <td>凯西</td>
            <td>24号道路｜野外遭遇｜Lv.12–15｜14%<br>25号道路｜野外遭遇｜Lv.13–16｜14%<br>5号道路｜野外遭遇｜Lv.16–19｜10%<br>6号道路｜野外遭遇｜Lv.17–20｜15%</td>
        </tr>
        <tr>
            <td>64</td>
            <td><img src="https://www.serebii.net/pokemon/art/064.png"></td>
            <td>勇基拉</td>
            <td>8号道路｜野外遭遇｜Lv.29–32｜10%<br>7号道路｜野外遭遇｜Lv.30–33｜10%</td>
        </tr>
        <tr>
            <td>65</td>
            <td><img src="https://www.serebii.net/pokemon/art/065.png"></td>
            <td>胡地</td>
            <td>华蓝洞窟（地下1楼）｜野外遭遇｜Lv.72–75｜10%</td>
        </tr>
        <tr>
            <td>66</td>
            <td><img src="https://www.serebii.net/pokemon/art/066.png"></td>
            <td>腕力</td>
            <td>10号道路（北）｜野外遭遇｜Lv.24–27｜10%<br>岩山隧道（1楼）｜野外遭遇｜Lv.25–28｜10%<br>岩山隧道（地下1楼）｜野外遭遇｜Lv.25–28｜14%</td>
        </tr>
        <tr>
            <td>67</td>
            <td><img src="https://www.serebii.net/pokemon/art/067.png"></td>
            <td>豪力</td>
            <td>冠军之路（1楼）｜野外遭遇｜Lv.61–64｜15%<br>冠军之路（2楼）｜野外遭遇｜Lv.61–64｜15%<br>冠军之路（3楼）｜野外遭遇｜Lv.61–64｜15%</td>
        </tr>
        <tr>
            <td>68</td>
            <td><img src="https://www.serebii.net/pokemon/art/068.png"></td>
            <td>怪力</td>
            <td>冠军之路（1楼）｜野外遭遇｜Lv.61–64｜5%<br>冠军之路（2楼）｜野外遭遇｜Lv.61–64｜5%<br>冠军之路（3楼）｜野外遭遇｜Lv.61–64｜5%<br>华蓝洞窟（2楼）｜野外遭遇｜Lv.72–75｜10%</td>
        </tr>
        <tr>
            <td>69</td>
            <td><img src="https://www.serebii.net/pokemon/art/069.png"></td>
            <td>喇叭芽</td>
            <td>1号道路｜野外遭遇｜Lv.2–4｜14%<br>2号道路（南）｜野外遭遇｜Lv.3–6｜9%<br>2号道路（北）｜野外遭遇｜Lv.5–8｜9%<br>25号道路｜野外遭遇｜Lv.13–16｜8%<br>5号道路｜野外遭遇｜Lv.16–19｜14%</td>
        </tr>
        <tr>
            <td>70</td>
            <td><img src="https://www.serebii.net/pokemon/art/070.png"></td>
            <td>口呆花</td>
            <td>25号道路｜野外遭遇｜Lv.13–16｜2%<br>7号道路｜野外遭遇｜Lv.30–33｜20%<br>12号道路（南）｜野外遭遇｜Lv.38–41｜14%<br>13号道路｜野外遭遇｜Lv.39–42｜15%<br>14号道路｜野外遭遇｜Lv.40–43｜20%</td>
        </tr>
        <tr>
            <td>71</td>
            <td><img src="https://www.serebii.net/pokemon/art/071.png"></td>
            <td>大食花</td>
            <td>21号道路｜野外遭遇｜Lv.57–60｜10%<br>华蓝洞窟（1楼）｜野外遭遇｜Lv.72–75｜10%</td>
        </tr>
        <tr>
            <td>72</td>
            <td><img src="https://www.serebii.net/pokemon/art/072.png"></td>
            <td>玛瑙水母</td>
            <td>22号道路｜冲浪遭遇｜Lv.42–45｜20%<br>4号道路（东）｜冲浪遭遇｜Lv.42–45｜20%<br>24号道路｜冲浪遭遇｜Lv.42–45｜20%<br>10号道路（北）｜冲浪遭遇｜Lv.42–45｜20%<br>12号道路（北）｜冲浪遭遇｜Lv.42–45｜20%<br>12号道路（南）｜冲浪遭遇｜Lv.42–45｜20%<br>13号道路｜冲浪遭遇｜Lv.42–45｜20%</td>
        </tr>
        <tr>
            <td>73</td>
            <td><img src="https://www.serebii.net/pokemon/art/073.png"></td>
            <td>毒刺水母</td>
            <td>22号道路｜冲浪遭遇｜Lv.42–45｜10%<br>4号道路（东）｜冲浪遭遇｜Lv.42–45｜10%<br>24号道路｜冲浪遭遇｜Lv.42–45｜10%<br>10号道路（北）｜冲浪遭遇｜Lv.42–45｜10%<br>12号道路（北）｜冲浪遭遇｜Lv.42–45｜10%<br>12号道路（南）｜冲浪遭遇｜Lv.42–45｜10%<br>13号道路｜冲浪遭遇｜Lv.42–45｜10%<br>19号道路｜冲浪遭遇｜Lv.49–52｜20%<br>20号道路（东）｜冲浪遭遇｜Lv.50–53｜30%<br>双子岛（地下3楼）｜冲浪遭遇｜Lv.51–54｜20%<br>双子岛（地下4楼）｜冲浪遭遇｜Lv.51–54｜20%<br>20号道路（西）｜冲浪遭遇｜Lv.52–55｜30%<br>21号道路｜冲浪遭遇｜Lv.57–60｜20%</td>
        </tr>
        <tr>
            <td>74</td>
            <td><img src="https://www.serebii.net/pokemon/art/074.png"></td>
            <td>小拳石</td>
            <td>月见山（1楼）｜野外遭遇｜Lv.9–12｜34%<br>月见山（地下1楼）｜野外遭遇｜Lv.9–12｜24%<br>月见山（地下2楼）｜野外遭遇｜Lv.9–12｜24%<br>地鼠洞穴｜野外遭遇｜Lv.19–22｜20%<br>岩山隧道（1楼）｜野外遭遇｜Lv.25–28｜20%<br>岩山隧道（地下1楼）｜野外遭遇｜Lv.25–28｜20%</td>
        </tr>
        <tr>
            <td>74</td>
            <td><img src="https://www.serebii.net/pokemon/art/074-a.png"></td>
            <td>小拳石（阿罗拉的样子）</td>
            <td>枯叶市｜交换｜Lv.20｜用小拳石交换得到</td>
        </tr>
        <tr>
            <td>75</td>
            <td><img src="https://www.serebii.net/pokemon/art/075.png"></td>
            <td>隆隆石</td>
            <td>岩山隧道（1楼）｜野外遭遇｜Lv.25–28｜5%<br>岩山隧道（地下1楼）｜野外遭遇｜Lv.25–28｜5%<br>冠军之路（1楼）｜野外遭遇｜Lv.61–64｜15%<br>冠军之路（2楼）｜野外遭遇｜Lv.61–64｜15%<br>冠军之路（3楼）｜野外遭遇｜Lv.61–64｜15%</td>
        </tr>
        <tr>
            <td>76</td>
            <td><img src="https://www.serebii.net/pokemon/art/076.png"></td>
            <td>隆隆岩</td>
            <td>冠军之路（1楼）｜野外遭遇｜Lv.61–64｜5%<br>冠军之路（2楼）｜野外遭遇｜Lv.61–64｜5%<br>冠军之路（3楼）｜野外遭遇｜Lv.61–64｜5%<br>华蓝洞窟（2楼）｜野外遭遇｜Lv.72–75｜10%</td>
        </tr>
        <tr>
            <td>77</td>
            <td><img src="https://www.serebii.net/pokemon/art/077.png"></td>
            <td>小火马</td>
            <td>22号道路｜野外遭遇｜Lv.2–5｜6%<br>17号道路｜野外遭遇｜Lv.45–48｜25%</td>
        </tr>
        <tr>
            <td>78</td>
            <td><img src="https://www.serebii.net/pokemon/art/078.png"></td>
            <td>烈焰马</td>
            <td>17号道路｜野外遭遇｜Lv.45–48｜5%<br>宝可梦屋（1楼）｜野外遭遇｜Lv.54–57｜10%<br>宝可梦屋（2楼）｜野外遭遇｜Lv.54–57｜10%<br>宝可梦屋（3楼）｜野外遭遇｜Lv.54–57｜10%</td>
        </tr>
        <tr>
            <td>79</td>
            <td><img src="https://www.serebii.net/pokemon/art/079.png"></td>
            <td>呆呆兽</td>
            <td>10号道路（北）｜野外遭遇｜Lv.24–27｜14%<br>12号道路（南）｜野外遭遇｜Lv.38–41｜10%</td>
        </tr>
        <tr>
            <td>80</td>
            <td><img src="https://www.serebii.net/pokemon/art/080.png"></td>
            <td>呆壳兽</td>
            <td>13号道路｜野外遭遇｜Lv.39–42｜10%<br>双子岛（1楼）｜野外遭遇｜Lv.51–54｜10%<br>双子岛（地下1楼）｜野外遭遇｜Lv.51–54｜10%<br>双子岛（地下2楼）｜野外遭遇｜Lv.51–54｜10%<br>双子岛（地下3楼）｜野外遭遇｜Lv.51–54｜10%<br>双子岛（地下4楼）｜野外遭遇｜Lv.51–54｜10%<br>华蓝洞窟（地下1楼）｜野外遭遇｜Lv.72–75｜10%</td>
        </tr>
        <tr>
            <td>81</td>
            <td><img src="https://www.serebii.net/pokemon/art/081.png"></td>
            <td>小磁怪</td>
            <td>6号道路｜野外遭遇｜Lv.17–20｜5%<br>11号道路｜野外遭遇｜Lv.20–23｜10%<br>11号道路｜空中遭遇｜Lv.70–73｜60%<br>10号道路（北）｜野外遭遇｜Lv.24–27｜15%<br>10号道路（北）｜空中遭遇｜Lv.70–73｜60%</td>
        </tr>
        <tr>
            <td>82</td>
            <td><img src="https://www.serebii.net/pokemon/art/082.png"></td>
            <td>三合一磁怪</td>
            <td>11号道路｜空中遭遇｜Lv.70–73｜30%<br>10号道路（北）｜空中遭遇｜Lv.70–73｜30%<br>无人发电厂｜野外遭遇｜Lv.53–56｜15%<br>华蓝洞窟（2楼）｜野外遭遇｜Lv.72–75｜10%</td>
        </tr>
        <tr>
            <td>83</td>
            <td><img src="https://www.serebii.net/pokemon/art/083.png"></td>
            <td>大葱鸭</td>
            <td>11号道路｜野外遭遇｜Lv.20–23｜5%<br>11号道路｜空中遭遇｜Lv.70–73｜10%<br>12号道路（南）｜野外遭遇｜Lv.38–41｜10%<br>13号道路｜野外遭遇｜Lv.39–42｜5%<br>13号道路｜空中遭遇｜Lv.70–73｜60%<br>14号道路｜空中遭遇｜Lv.70–73｜60%</td>
        </tr>
        <tr>
            <td>84</td>
            <td><img src="https://www.serebii.net/pokemon/art/084.png"></td>
            <td>嘟嘟</td>
            <td>22号道路｜野外遭遇｜Lv.2–5｜6%<br>18号道路｜野外遭遇｜Lv.44–47｜15%<br>17号道路｜野外遭遇｜Lv.45–48｜24%<br>17号道路｜空中遭遇｜Lv.70–73｜60%<br>16号道路｜野外遭遇｜Lv.46–49｜15%<br>16号道路｜空中遭遇｜Lv.70–73｜60%</td>
        </tr>
        <tr>
            <td>85</td>
            <td><img src="https://www.serebii.net/pokemon/art/085.png"></td>
            <td>嘟嘟利</td>
            <td>18号道路｜野外遭遇｜Lv.44–47｜5%<br>17号道路｜野外遭遇｜Lv.45–48｜5%<br>17号道路｜空中遭遇｜Lv.70–73｜40%<br>16号道路｜野外遭遇｜Lv.46–49｜10%<br>16号道路｜空中遭遇｜Lv.70–73｜40%<br>华蓝洞窟（2楼）｜野外遭遇｜Lv.72–75｜10%</td>
        </tr>
        <tr>
            <td>86</td>
            <td><img src="https://www.serebii.net/pokemon/art/086.png"></td>
            <td>小海狮</td>
            <td>12号道路（南）｜野外遭遇｜Lv.38–41｜10%<br>双子岛（1楼）｜野外遭遇｜Lv.51–54｜20%<br>双子岛（地下1楼）｜野外遭遇｜Lv.51–54｜20%<br>双子岛（地下2楼）｜野外遭遇｜Lv.51–54｜20%<br>双子岛（地下3楼）｜野外遭遇｜Lv.51–54｜20%</td>
        </tr>
        <tr>
            <td>87</td>
            <td><img src="https://www.serebii.net/pokemon/art/087.png"></td>
            <td>白海狮</td>
            <td>双子岛（1楼）｜野外遭遇｜Lv.51–54｜5%<br>双子岛（地下1楼）｜野外遭遇｜Lv.51–54｜5%<br>双子岛（地下2楼）｜野外遭遇｜Lv.51–54｜5%<br>双子岛（地下3楼）｜野外遭遇｜Lv.51–54｜5%<br>双子岛（地下4楼）｜野外遭遇｜Lv.51–54｜10%</td>
        </tr>
        <tr>
            <td>88</td>
            <td><img src="https://www.serebii.net/pokemon/art/088.png"></td>
            <td>臭泥</td>
            <td>地鼠洞穴｜野外遭遇｜Lv.19–22｜10%<br>18号道路｜野外遭遇｜Lv.44–47｜10%</td>
        </tr>
        <tr>
            <td>88</td>
            <td><img src="https://www.serebii.net/pokemon/art/088-a.png"></td>
            <td>臭泥（阿罗拉的样子）</td>
            <td>红莲岛｜交换｜Lv.55｜用臭泥交换得到</td>
        </tr>
        <tr>
            <td>89</td>
            <td><img src="https://www.serebii.net/pokemon/art/089.png"></td>
            <td>臭臭泥</td>
            <td>18号道路｜野外遭遇｜Lv.44–47｜5%<br>无人发电厂｜野外遭遇｜Lv.53–56｜10%<br>宝可梦屋（1楼）｜野外遭遇｜Lv.54–57｜10%<br>宝可梦屋（2楼）｜野外遭遇｜Lv.54–57｜10%<br>宝可梦屋（3楼）｜野外遭遇｜Lv.54–57｜10%<br>宝可梦屋（地下1楼）｜野外遭遇｜Lv.54–57｜10%</td>
        </tr>
        <tr>
            <td>90</td>
            <td><img src="https://www.serebii.net/pokemon/art/090.png"></td>
            <td>大舌贝</td>
            <td>11号道路｜冲浪遭遇｜Lv.42–45｜20%<br>双子岛（地下3楼）｜冲浪遭遇｜Lv.51–54｜30%</td>
        </tr>
        <tr>
            <td>91</td>
            <td><img src="https://www.serebii.net/pokemon/art/091.png"></td>
            <td>刺甲贝</td>
            <td>11号道路｜冲浪遭遇｜Lv.42–45｜10%<br>20号道路（东）｜冲浪遭遇｜Lv.50–53｜10%<br>双子岛（地下3楼）｜冲浪遭遇｜Lv.51–54｜10%<br>双子岛（地下4楼）｜冲浪遭遇｜Lv.51–54｜30%<br>20号道路（西）｜冲浪遭遇｜Lv.52–55｜10%<br>21号道路｜冲浪遭遇｜Lv.57–60｜10%<br>华蓝洞窟（1楼）｜冲浪遭遇｜Lv.72–75｜20%<br>华蓝洞窟（地下1楼）｜冲浪遭遇｜Lv.72–75｜20%</td>
        </tr>
        <tr>
            <td>92</td>
            <td><img src="https://www.serebii.net/pokemon/art/092.png"></td>
            <td>鬼斯</td>
            <td>岩山隧道（1楼）｜野外遭遇｜Lv.25–28｜10%<br>10号道路（南）｜空中遭遇｜Lv.70–73｜60%<br>宝可梦塔（3楼）｜野外遭遇｜Lv.34–37｜40%<br>宝可梦塔（4楼）｜野外遭遇｜Lv.34–37｜40%<br>宝可梦塔（5楼）｜野外遭遇｜Lv.34–37｜40%<br>宝可梦塔（6楼）｜野外遭遇｜Lv.34–37｜25%<br>12号道路（南）｜空中遭遇｜Lv.70–73｜60%</td>
        </tr>
        <tr>
            <td>93</td>
            <td><img src="https://www.serebii.net/pokemon/art/093.png"></td>
            <td>鬼斯通</td>
            <td>10号道路（南）｜空中遭遇｜Lv.70–73｜30%<br>宝可梦塔（3楼）｜野外遭遇｜Lv.34–37｜10%<br>宝可梦塔（4楼）｜野外遭遇｜Lv.34–37｜10%<br>宝可梦塔（5楼）｜野外遭遇｜Lv.34–37｜10%<br>宝可梦塔（6楼）｜野外遭遇｜Lv.34–37｜10%<br>12号道路（南）｜空中遭遇｜Lv.70–73｜30%</td>
        </tr>
        <tr>
            <td>94</td>
            <td><img src="https://www.serebii.net/pokemon/art/094.png"></td>
            <td>耿鬼</td>
            <td>10号道路（南）｜空中遭遇｜Lv.70–73｜10%<br>宝可梦塔（6楼）｜野外遭遇｜Lv.34–37｜5%<br>12号道路（南）｜空中遭遇｜Lv.70–73｜10%<br>华蓝洞窟（地下1楼）｜野外遭遇｜Lv.72–75｜10%</td>
        </tr>
        <tr>
            <td>95</td>
            <td><img src="https://www.serebii.net/pokemon/art/095.png"></td>
            <td>大岩蛇</td>
            <td>月见山（1楼）｜野外遭遇｜Lv.9–12｜5%<br>月见山（地下1楼）｜野外遭遇｜Lv.9–12｜5%<br>月见山（地下2楼）｜野外遭遇｜Lv.9–12｜9%<br>地鼠洞穴｜野外遭遇｜Lv.19–22｜10%<br>岩山隧道（1楼）｜野外遭遇｜Lv.25–28｜5%<br>岩山隧道（地下1楼）｜野外遭遇｜Lv.25–28｜9%<br>冠军之路（1楼）｜野外遭遇｜Lv.61–64｜15%<br>冠军之路（2楼）｜野外遭遇｜Lv.61–64｜15%<br>冠军之路（3楼）｜野外遭遇｜Lv.61–64｜15%</td>
        </tr>
        <tr>
            <td>96</td>
            <td><img src="https://www.serebii.net/pokemon/art/096.png"></td>
            <td>催眠貘</td>
            <td>6号道路｜野外遭遇｜Lv.17–20｜5%<br>11号道路｜野外遭遇｜Lv.20–23｜10%</td>
        </tr>
        <tr>
            <td>97</td>
            <td><img src="https://www.serebii.net/pokemon/art/097.png"></td>
            <td>引梦貘人</td>
            <td>宝可梦屋（地下1楼）｜野外遭遇｜Lv.54–57｜10%<br>华蓝洞窟（地下1楼）｜野外遭遇｜Lv.72–75｜10%</td>
        </tr>
        <tr>
            <td>98</td>
            <td><img src="https://www.serebii.net/pokemon/art/098.png"></td>
            <td>大钳蟹</td>
            <td>25号道路｜野外遭遇｜Lv.13–16｜20%<br>10号道路（北）｜野外遭遇｜Lv.24–27｜14%</td>
        </tr>
        <tr>
            <td>99</td>
            <td><img src="https://www.serebii.net/pokemon/art/099.png"></td>
            <td>巨钳蟹</td>
            <td>12号道路（南）｜野外遭遇｜Lv.38–41｜5%<br>13号道路｜野外遭遇｜Lv.39–42｜10%<br>双子岛（1楼）｜野外遭遇｜Lv.51–54｜10%<br>双子岛（地下1楼）｜野外遭遇｜Lv.51–54｜10%<br>双子岛（地下2楼）｜野外遭遇｜Lv.51–54｜10%<br>双子岛（地下3楼）｜野外遭遇｜Lv.51–54｜10%<br>双子岛（地下4楼）｜野外遭遇｜Lv.51–54｜10%<br>华蓝洞窟（地下1楼）｜野外遭遇｜Lv.72–75｜10%</td>
        </tr>
        <tr>
            <td>100</td>
            <td><img src="https://www.serebii.net/pokemon/art/100.png"></td>
            <td>霹雳电球</td>
            <td>10号道路（北）｜野外遭遇｜Lv.24–27｜15%</td>
        </tr>
        <tr>
            <td>101</td>
            <td><img src="https://www.serebii.net/pokemon/art/101.png"></td>
            <td>顽皮雷弹</td>
            <td>无人发电厂｜野外遭遇｜Lv.53–56｜15%<br>华蓝洞窟（2楼）｜野外遭遇｜Lv.72–75｜10%<br>无人发电厂｜固定遭遇｜Lv.55｜共4只</td>
        </tr>
        <tr>
            <td>102</td>
            <td><img src="https://www.serebii.net/pokemon/art/102.png"></td>
            <td>蛋蛋</td>
            <td>15号道路｜野外遭遇｜Lv.41–44｜15%</td>
        </tr>
        <tr>
            <td>103</td>
            <td><img src="https://www.serebii.net/pokemon/art/103.png"></td>
            <td>椰蛋树</td>
            <td>21号道路｜野外遭遇｜Lv.57–60｜10%</td>
        </tr>
        <tr>
            <td>104</td>
            <td><img src="https://www.serebii.net/pokemon/art/104.png"></td>
            <td>卡拉卡拉</td>
            <td>岩山隧道（1楼）｜野外遭遇｜Lv.25–28｜10%<br>岩山隧道（地下1楼）｜野外遭遇｜Lv.25–28｜14%<br>宝可梦塔（3楼）｜野外遭遇｜Lv.34–37｜14%<br>宝可梦塔（4楼）｜野外遭遇｜Lv.34–37｜14%<br>宝可梦塔（5楼）｜野外遭遇｜Lv.34–37｜14%<br>宝可梦塔（6楼）｜野外遭遇｜Lv.34–37｜14%</td>
        </tr>
        <tr>
            <td>105</td>
            <td><img src="https://www.serebii.net/pokemon/art/105.png"></td>
            <td>嘎啦嘎啦</td>
            <td>宝可梦塔（3楼）｜野外遭遇｜Lv.34–37｜2%<br>宝可梦塔（4楼）｜野外遭遇｜Lv.34–37｜2%<br>宝可梦塔（5楼）｜野外遭遇｜Lv.34–37｜2%<br>宝可梦塔（6楼）｜野外遭遇｜Lv.34–37｜5%<br>冠军之路（1楼）｜野外遭遇｜Lv.61–64｜10%<br>冠军之路（2楼）｜野外遭遇｜Lv.61–64｜10%<br>冠军之路（3楼）｜野外遭遇｜Lv.61–64｜10%<br>华蓝洞窟（2楼）｜野外遭遇｜Lv.72–75｜10%</td>
        </tr>
        <tr>
            <td>106</td>
            <td><img src="https://www.serebii.net/pokemon/art/106.png"></td>
            <td>飞腿郎</td>
            <td>格斗道场｜礼物｜Lv.40｜二者只能选一只<br>冠军之路（1楼）｜野外遭遇｜Lv.61–64｜5%<br>冠军之路（2楼）｜野外遭遇｜Lv.61–64｜稀有出现</td>
        </tr>
        <tr>
            <td>107</td>
            <td><img src="https://www.serebii.net/pokemon/art/107.png"></td>
            <td>快拳郎</td>
            <td>格斗道场｜礼物｜Lv.40｜二者只能选一只<br>冠军之路（1楼）｜野外遭遇｜Lv.61–64｜5%<br>冠军之路（3楼）｜野外遭遇｜Lv.61–64｜稀有出现</td>
        </tr>
        <tr>
            <td>108</td>
            <td><img src="https://www.serebii.net/pokemon/art/108.png"></td>
            <td>大舌头</td>
            <td>18号道路｜野外遭遇｜Lv.44–47｜5%<br>宝可梦屋（地下1楼）｜野外遭遇｜Lv.54–57｜10%<br>华蓝洞窟（2楼）｜野外遭遇｜Lv.72–75｜10%</td>
        </tr>
        <tr>
            <td>109</td>
            <td><img src="https://www.serebii.net/pokemon/art/109.png"></td>
            <td>瓦斯弹</td>
            <td>8号道路｜空中遭遇｜Lv.70–73｜60%<br>7号道路｜空中遭遇｜Lv.70–73｜60%<br>宝可梦塔（3楼）｜野外遭遇｜Lv.34–37｜14%<br>宝可梦塔（4楼）｜野外遭遇｜Lv.34–37｜14%<br>宝可梦塔（5楼）｜野外遭遇｜Lv.34–37｜14%<br>宝可梦塔（6楼）｜野外遭遇｜Lv.34–37｜14%<br>18号道路｜野外遭遇｜Lv.44–47｜10%</td>
        </tr>
        <tr>
            <td>110</td>
            <td><img src="https://www.serebii.net/pokemon/art/110.png"></td>
            <td>双弹瓦斯</td>
            <td>8号道路｜空中遭遇｜Lv.70–73｜40%<br>7号道路｜空中遭遇｜Lv.70–73｜40%<br>15号道路｜空中遭遇｜Lv.70–73｜10%<br>18号道路｜野外遭遇｜Lv.44–47｜5%<br>18号道路｜空中遭遇｜Lv.70–73｜10%<br>无人发电厂｜野外遭遇｜Lv.53–56｜10%<br>宝可梦屋（1楼）｜野外遭遇｜Lv.54–57｜10%<br>宝可梦屋（2楼）｜野外遭遇｜Lv.54–57｜10%<br>宝可梦屋（3楼）｜野外遭遇｜Lv.54–57｜10%<br>宝可梦屋（地下1楼）｜野外遭遇｜Lv.54–57｜10%</td>
        </tr>
        <tr>
            <td>111</td>
            <td><img src="https://www.serebii.net/pokemon/art/111.png"></td>
            <td>独角犀牛</td>
            <td>月见山（地下2楼）｜野外遭遇｜Lv.9–12｜5%<br>地鼠洞穴｜野外遭遇｜Lv.19–22｜5%<br>岩山隧道（1楼）｜野外遭遇｜Lv.25–28｜5%<br>岩山隧道（地下1楼）｜野外遭遇｜Lv.25–28｜9%<br>15号道路｜野外遭遇｜Lv.41–44｜5%</td>
        </tr>
        <tr>
            <td>112</td>
            <td><img src="https://www.serebii.net/pokemon/art/112.png"></td>
            <td>钻角犀兽</td>
            <td>冠军之路（1楼）｜野外遭遇｜Lv.61–64｜10%<br>冠军之路（2楼）｜野外遭遇｜Lv.61–64｜10%<br>冠军之路（3楼）｜野外遭遇｜Lv.61–64｜10%<br>华蓝洞窟（2楼）｜野外遭遇｜Lv.72–75｜10%</td>
        </tr>
        <tr>
            <td>113</td>
            <td><img src="https://www.serebii.net/pokemon/art/113.png"></td>
            <td>吉利蛋</td>
            <td>月见山（1楼）｜野外遭遇｜Lv.9–12｜稀有出现<br>月见山（地下1楼）｜野外遭遇｜Lv.9–12｜稀有出现<br>月见山（地下2楼）｜野外遭遇｜Lv.9–12｜稀有出现<br>5号道路｜野外遭遇｜Lv.16–19｜稀有出现<br>6号道路｜野外遭遇｜Lv.17–20｜稀有出现<br>地鼠洞穴｜野外遭遇｜Lv.19–22｜稀有出现<br>11号道路｜野外遭遇｜Lv.20–23｜稀有出现<br>9号道路｜野外遭遇｜Lv.23–26｜稀有出现<br>10号道路（北）｜野外遭遇｜Lv.24–27｜稀有出现<br>8号道路｜野外遭遇｜Lv.29–32｜稀有出现<br>宝可梦塔（3楼）｜野外遭遇｜Lv.34–37｜稀有出现<br>宝可梦塔（4楼）｜野外遭遇｜Lv.34–37｜稀有出现<br>宝可梦塔（5楼）｜野外遭遇｜Lv.34–37｜稀有出现<br>宝可梦塔（6楼）｜野外遭遇｜Lv.34–37｜稀有出现<br>12号道路（南）｜野外遭遇｜Lv.38–41｜稀有出现<br>13号道路｜野外遭遇｜Lv.39–42｜4%<br>13号道路｜野外遭遇｜Lv.39–42｜稀有出现<br>14号道路｜野外遭遇｜Lv.40–43｜5%<br>14号道路｜野外遭遇｜Lv.40–43｜稀有出现<br>15号道路｜野外遭遇｜Lv.41–44｜5%<br>15号道路｜野外遭遇｜Lv.41–44｜稀有出现<br>18号道路｜野外遭遇｜Lv.44–47｜稀有出现<br>17号道路｜野外遭遇｜Lv.45–48｜稀有出现<br>16号道路｜野外遭遇｜Lv.46–49｜稀有出现<br>无人发电厂｜野外遭遇｜Lv.53–56｜稀有出现<br>宝可梦屋（1楼）｜野外遭遇｜Lv.54–57｜稀有出现<br>宝可梦屋（2楼）｜野外遭遇｜Lv.54–57｜稀有出现<br>宝可梦屋（3楼）｜野外遭遇｜Lv.54–57｜稀有出现<br>宝可梦屋（地下1楼）｜野外遭遇｜Lv.54–57｜稀有出现<br>21号道路｜野外遭遇｜Lv.57–60｜稀有出现<br>23号道路｜野外遭遇｜Lv.60–63｜稀有出现<br>冠军之路（1楼）｜野外遭遇｜Lv.61–64｜稀有出现<br>华蓝洞窟（2楼）｜野外遭遇｜Lv.72–75｜10%</td>
        </tr>
        <tr>
            <td>114</td>
            <td><img src="https://www.serebii.net/pokemon/art/114.png"></td>
            <td>蔓藤怪</td>
            <td>12号道路（南）｜野外遭遇｜Lv.38–41｜2%<br>13号道路｜野外遭遇｜Lv.39–42｜5%<br>15号道路｜野外遭遇｜Lv.41–44｜15%<br>21号道路｜野外遭遇｜Lv.57–60｜5%</td>
        </tr>
        <tr>
            <td>115</td>
            <td><img src="https://www.serebii.net/pokemon/art/115.png"></td>
            <td>袋兽</td>
            <td>岩山隧道（地下1楼）｜野外遭遇｜Lv.25–28｜2%<br>15号道路｜野外遭遇｜Lv.41–44｜5%</td>
        </tr>
        <tr>
            <td>116</td>
            <td><img src="https://www.serebii.net/pokemon/art/116.png"></td>
            <td>墨海马</td>
            <td>25号道路｜冲浪遭遇｜Lv.42–45｜20%<br>6号道路｜冲浪遭遇｜Lv.42–45｜20%<br>12号道路（北）｜冲浪遭遇｜Lv.42–45｜20%<br>12号道路（南）｜冲浪遭遇｜Lv.42–45｜20%<br>13号道路｜冲浪遭遇｜Lv.42–45｜20%</td>
        </tr>
        <tr>
            <td>117</td>
            <td><img src="https://www.serebii.net/pokemon/art/117.png"></td>
            <td>海刺龙</td>
            <td>25号道路｜冲浪遭遇｜Lv.42–45｜10%<br>6号道路｜冲浪遭遇｜Lv.42–45｜10%<br>12号道路（北）｜冲浪遭遇｜Lv.42–45｜10%<br>12号道路（南）｜冲浪遭遇｜Lv.42–45｜10%<br>13号道路｜冲浪遭遇｜Lv.42–45｜10%<br>20号道路（东）｜冲浪遭遇｜Lv.50–53｜20%<br>双子岛（地下3楼）｜冲浪遭遇｜Lv.51–54｜30%<br>双子岛（地下4楼）｜冲浪遭遇｜Lv.51–54｜10%<br>20号道路（西）｜冲浪遭遇｜Lv.52–55｜20%<br>23号道路｜冲浪遭遇｜Lv.60–63｜20%<br>华蓝洞窟（1楼）｜冲浪遭遇｜Lv.72–75｜20%<br>华蓝洞窟（地下1楼）｜冲浪遭遇｜Lv.72–75｜20%</td>
        </tr>
        <tr>
            <td>118</td>
            <td><img src="https://www.serebii.net/pokemon/art/118.png"></td>
            <td>角金鱼</td>
            <td>22号道路｜冲浪遭遇｜Lv.42–45｜20%<br>25号道路｜冲浪遭遇｜Lv.42–45｜20%<br>6号道路｜冲浪遭遇｜Lv.42–45｜20%</td>
        </tr>
        <tr>
            <td>119</td>
            <td><img src="https://www.serebii.net/pokemon/art/119.png"></td>
            <td>金鱼王</td>
            <td>22号道路｜冲浪遭遇｜Lv.42–45｜10%<br>25号道路｜冲浪遭遇｜Lv.42–45｜10%<br>6号道路｜冲浪遭遇｜Lv.42–45｜10%<br>19号道路｜冲浪遭遇｜Lv.49–52｜30%<br>21号道路｜冲浪遭遇｜Lv.57–60｜30%<br>23号道路｜冲浪遭遇｜Lv.60–63｜30%<br>华蓝洞窟（1楼）｜冲浪遭遇｜Lv.72–75｜20%<br>华蓝洞窟（地下1楼）｜冲浪遭遇｜Lv.72–75｜20%</td>
        </tr>
        <tr>
            <td>120</td>
            <td><img src="https://www.serebii.net/pokemon/art/120.png"></td>
            <td>海星星</td>
            <td>4号道路（东）｜冲浪遭遇｜Lv.42–45｜20%<br>24号道路｜冲浪遭遇｜Lv.42–45｜20%<br>11号道路｜冲浪遭遇｜Lv.42–45｜20%<br>18号道路｜冲浪遭遇｜Lv.44–47｜20%</td>
        </tr>
        <tr>
            <td>121</td>
            <td><img src="https://www.serebii.net/pokemon/art/121.png"></td>
            <td>宝石海星</td>
            <td>4号道路（东）｜冲浪遭遇｜Lv.42–45｜10%<br>24号道路｜冲浪遭遇｜Lv.42–45｜10%<br>11号道路｜冲浪遭遇｜Lv.42–45｜10%<br>18号道路｜冲浪遭遇｜Lv.44–47｜10%<br>19号道路｜冲浪遭遇｜Lv.49–52｜10%<br>20号道路（东）｜冲浪遭遇｜Lv.50–53｜10%<br>双子岛（地下3楼）｜冲浪遭遇｜Lv.51–54｜10%<br>双子岛（地下4楼）｜冲浪遭遇｜Lv.51–54｜30%<br>20号道路（西）｜冲浪遭遇｜Lv.52–55｜10%<br>21号道路｜冲浪遭遇｜Lv.57–60｜10%<br>华蓝洞窟（1楼）｜冲浪遭遇｜Lv.72–75｜20%<br>华蓝洞窟（地下1楼）｜冲浪遭遇｜Lv.72–75｜20%</td>
        </tr>
        <tr>
            <td>122</td>
            <td><img src="https://www.serebii.net/pokemon/art/122.png"></td>
            <td>魔墙人偶</td>
            <td>2号道路（北）｜野外遭遇｜Lv.5–8｜2%<br>11号道路｜野外遭遇｜Lv.20–23｜5%<br>16号道路｜野外遭遇｜Lv.46–49｜5%<br>21号道路｜野外遭遇｜Lv.57–60｜5%<br>华蓝洞窟（地下1楼）｜野外遭遇｜Lv.72–75｜10%</td>
        </tr>
        <tr>
            <td>123</td>
            <td><img src="https://www.serebii.net/pokemon/art/123.png"></td>
            <td>飞天螳螂</td>
            <td>2号道路（南）｜空中遭遇｜Lv.70–73｜10%<br>常磐森林｜野外遭遇｜Lv.4–7｜2%<br>2号道路（北）｜空中遭遇｜Lv.70–73｜10%<br>13号道路｜空中遭遇｜Lv.70–73｜10%<br>14号道路｜野外遭遇｜Lv.40–43｜5%<br>14号道路｜空中遭遇｜Lv.70–73｜10%<br>15号道路｜野外遭遇｜Lv.41–44｜10%</td>
        </tr>
        <tr>
            <td>124</td>
            <td><img src="https://www.serebii.net/pokemon/art/124.png"></td>
            <td>迷唇姐</td>
            <td>24号道路｜野外遭遇｜Lv.12–15｜2%<br>双子岛（1楼）｜野外遭遇｜Lv.51–54｜5%<br>双子岛（地下1楼）｜野外遭遇｜Lv.51–54｜5%<br>双子岛（地下2楼）｜野外遭遇｜Lv.51–54｜5%<br>双子岛（地下3楼）｜野外遭遇｜Lv.51–54｜5%<br>双子岛（地下4楼）｜野外遭遇｜Lv.51–54｜10%<br>华蓝洞窟（地下1楼）｜野外遭遇｜Lv.72–75｜10%</td>
        </tr>
        <tr>
            <td>125</td>
            <td><img src="https://www.serebii.net/pokemon/art/125.png"></td>
            <td>电击兽</td>
            <td>10号道路（北）｜野外遭遇｜Lv.24–27｜2%<br>无人发电厂｜野外遭遇｜Lv.53–56｜10%</td>
        </tr>
        <tr>
            <td>126</td>
            <td><img src="https://www.serebii.net/pokemon/art/126.png"></td>
            <td>鸭嘴火兽</td>
            <td>宝可梦塔（6楼）｜野外遭遇｜Lv.34–37｜2%<br>宝可梦屋（1楼）｜野外遭遇｜Lv.54–57｜5%<br>宝可梦屋（2楼）｜野外遭遇｜Lv.54–57｜5%<br>宝可梦屋（3楼）｜野外遭遇｜Lv.54–57｜10%<br>宝可梦屋（地下1楼）｜野外遭遇｜Lv.54–57｜10%</td>
        </tr>
        <tr>
            <td>127</td>
            <td><img src="https://www.serebii.net/pokemon/art/127.png"></td>
            <td>凯罗斯</td>
            <td>常磐森林｜野外遭遇｜Lv.4–7｜2%<br>14号道路｜野外遭遇｜Lv.40–43｜5%<br>15号道路｜野外遭遇｜Lv.41–44｜10%</td>
        </tr>
        <tr>
            <td>128</td>
            <td><img src="https://www.serebii.net/pokemon/art/128.png"></td>
            <td>肯泰罗</td>
            <td>14号道路｜野外遭遇｜Lv.40–43｜5%<br>15号道路｜野外遭遇｜Lv.41–44｜5%</td>
        </tr>
        <tr>
            <td>129</td>
            <td><img src="https://www.serebii.net/pokemon/art/129.png"></td>
            <td>鲤鱼王</td>
            <td>22号道路｜冲浪遭遇｜Lv.42–45｜40%<br>4号道路（西）｜礼物｜Lv.10<br>4号道路（东）｜冲浪遭遇｜Lv.42–45｜40%<br>24号道路｜冲浪遭遇｜Lv.42–45｜40%<br>25号道路｜冲浪遭遇｜Lv.42–45｜40%<br>6号道路｜冲浪遭遇｜Lv.42–45｜40%<br>11号道路｜冲浪遭遇｜Lv.42–45｜40%<br>10号道路（北）｜冲浪遭遇｜Lv.42–45｜40%<br>12号道路（北）｜冲浪遭遇｜Lv.42–45｜40%<br>12号道路（南）｜冲浪遭遇｜Lv.42–45｜40%<br>13号道路｜冲浪遭遇｜Lv.42–45｜40%<br>18号道路｜冲浪遭遇｜Lv.44–47｜40%</td>
        </tr>
        <tr>
            <td>130</td>
            <td><img src="https://www.serebii.net/pokemon/art/130.png"></td>
            <td>暴鲤龙</td>
            <td>19号道路｜冲浪遭遇｜Lv.49–52｜30%<br>19号道路｜空中遭遇｜Lv.70–73｜30%<br>20号道路（东）｜冲浪遭遇｜Lv.50–53｜30%<br>20号道路（东）｜空中遭遇｜Lv.70–73｜30%<br>20号道路（西）｜冲浪遭遇｜Lv.52–55｜30%<br>20号道路（西）｜空中遭遇｜Lv.70–73｜30%<br>21号道路｜冲浪遭遇｜Lv.57–60｜30%<br>21号道路｜空中遭遇｜Lv.70–73｜30%<br>23号道路｜冲浪遭遇｜Lv.60–63｜30%<br>华蓝洞窟（1楼）｜冲浪遭遇｜Lv.72–75｜20%<br>华蓝洞窟（地下1楼）｜冲浪遭遇｜Lv.72–75｜20%</td>
        </tr>
        <tr>
            <td>131</td>
            <td><img src="https://www.serebii.net/pokemon/art/131.png"></td>
            <td>拉普拉斯</td>
            <td>西尔佛公司（7楼）｜礼物｜Lv.40<br>19号道路｜冲浪遭遇｜Lv.49–52｜稀有出现<br>20号道路（东）｜冲浪遭遇｜Lv.50–53｜稀有出现<br>双子岛（地下4楼）｜冲浪遭遇｜Lv.51–54｜10%<br>20号道路（西）｜冲浪遭遇｜Lv.52–55｜稀有出现<br>23号道路｜冲浪遭遇｜Lv.60–63｜10%</td>
        </tr>
        <tr>
            <td>132</td>
            <td><img src="https://www.serebii.net/pokemon/art/132.png"></td>
            <td>百变怪</td>
            <td>13号道路｜野外遭遇｜Lv.39–42｜2%<br>14号道路｜野外遭遇｜Lv.40–43｜5%<br>宝可梦屋（1楼）｜野外遭遇｜Lv.54–57｜5%<br>宝可梦屋（2楼）｜野外遭遇｜Lv.54–57｜5%<br>宝可梦屋（3楼）｜野外遭遇｜Lv.54–57｜5%<br>宝可梦屋（地下1楼）｜野外遭遇｜Lv.54–57｜20%<br>21号道路｜野外遭遇｜Lv.57–60｜5%<br>华蓝洞窟（地下1楼）｜野外遭遇｜Lv.72–75｜10%</td>
        </tr>
        <tr>
            <td>133</td>
            <td><img src="https://www.serebii.net/pokemon/art/133.png"></td>
            <td>伊布</td>
            <td>真新镇｜礼物｜Lv.5｜《Let's Go! 伊布》初始伙伴<br>22号道路｜野外遭遇｜Lv.2–5｜2%<br>7号道路｜野外遭遇｜Lv.30–33｜5%<br>17号道路｜野外遭遇｜Lv.45–48｜10%<br>16号道路｜野外遭遇｜Lv.46–49｜10%</td>
        </tr>
        <tr>
            <td>134</td>
            <td><img src="https://www.serebii.net/pokemon/art/134.png"></td>
            <td>水伊布</td>
            <td>双子岛（地下4楼）｜野外遭遇｜Lv.51–54｜5%</td>
        </tr>
        <tr>
            <td>135</td>
            <td><img src="https://www.serebii.net/pokemon/art/135.png"></td>
            <td>雷伊布</td>
            <td>无人发电厂｜野外遭遇｜Lv.53–56｜5%</td>
        </tr>
        <tr>
            <td>136</td>
            <td><img src="https://www.serebii.net/pokemon/art/136.png"></td>
            <td>火伊布</td>
            <td>宝可梦屋（3楼）｜野外遭遇｜Lv.54–57｜5%</td>
        </tr>
        <tr>
            <td>137</td>
            <td><img src="https://www.serebii.net/pokemon/art/137.png"></td>
            <td>多边兽</td>
            <td>7号道路｜野外遭遇｜Lv.30–33｜稀有出现<br>金黄市｜礼物｜Lv.40｜救出西尔佛公司之后<br>16号道路｜野外遭遇｜Lv.46–49｜5%<br>无人发电厂｜野外遭遇｜Lv.53–56｜10%</td>
        </tr>
        <tr>
            <td>138</td>
            <td><img src="https://www.serebii.net/pokemon/art/138.png"></td>
            <td>菊石兽</td>
            <td>月见山（地下2楼）｜野外遭遇｜Lv.9–12｜2%<br>红莲岛｜礼物｜Lv.55｜化石复活</td>
        </tr>
        <tr>
            <td>139</td>
            <td><img src="https://www.serebii.net/pokemon/art/139.png"></td>
            <td>多刺菊石兽</td>
            <td>冠军之路（2楼）｜野外遭遇｜Lv.61–64｜5%</td>
        </tr>
        <tr>
            <td>140</td>
            <td><img src="https://www.serebii.net/pokemon/art/140.png"></td>
            <td>化石盔</td>
            <td>月见山（地下2楼）｜野外遭遇｜Lv.9–12｜2%<br>红莲岛｜礼物｜Lv.55｜化石复活</td>
        </tr>
        <tr>
            <td>141</td>
            <td><img src="https://www.serebii.net/pokemon/art/141.png"></td>
            <td>镰刀盔</td>
            <td>冠军之路（2楼）｜野外遭遇｜Lv.61–64｜5%</td>
        </tr>
        <tr>
            <td>142</td>
            <td><img src="https://www.serebii.net/pokemon/art/142.png"></td>
            <td>化石翼龙</td>
            <td>10号道路（北）｜空中遭遇｜Lv.70–73｜9%<br>岩山隧道（地下1楼）｜野外遭遇｜Lv.25–28｜2%<br>红莲岛｜礼物｜Lv.55｜化石复活<br>23号道路｜空中遭遇｜Lv.70–73｜30%<br>冠军之路（3楼）｜野外遭遇｜Lv.61–64｜5%</td>
        </tr>
        <tr>
            <td>143</td>
            <td><img src="https://www.serebii.net/pokemon/art/143.png"></td>
            <td>卡比兽</td>
            <td>23号道路｜野外遭遇｜Lv.60–63｜5%<br>华蓝洞窟（1楼）｜野外遭遇｜Lv.72–75｜稀有出现<br>华蓝洞窟（2楼）｜野外遭遇｜Lv.72–75｜稀有出现<br>华蓝洞窟（地下1楼）｜野外遭遇｜Lv.72–75｜稀有出现<br>12号道路（南）｜固定遭遇｜Lv.40｜全能力+1<br>16号道路｜固定遭遇｜Lv.50｜全能力+1</td>
        </tr>
        <tr>
            <td>144</td>
            <td><img src="https://www.serebii.net/pokemon/art/144.png"></td>
            <td>急冻鸟</td>
            <td>1号道路｜空中遭遇｜Lv.70–73｜稀有出现<br>22号道路｜空中遭遇｜Lv.70–73｜稀有出现<br>2号道路（南）｜空中遭遇｜Lv.70–73｜稀有出现<br>2号道路（北）｜空中遭遇｜Lv.70–73｜稀有出现<br>3号道路｜空中遭遇｜Lv.70–73｜稀有出现<br>4号道路（西）｜空中遭遇｜Lv.70–73｜稀有出现<br>4号道路（东）｜空中遭遇｜Lv.70–73｜稀有出现<br>24号道路｜空中遭遇｜Lv.70–73｜稀有出现<br>25号道路｜空中遭遇｜Lv.70–73｜稀有出现<br>6号道路｜空中遭遇｜Lv.70–73｜稀有出现<br>11号道路｜空中遭遇｜Lv.70–73｜稀有出现<br>9号道路｜空中遭遇｜Lv.70–73｜稀有出现<br>10号道路（北）｜空中遭遇｜Lv.70–73｜稀有出现<br>10号道路（南）｜空中遭遇｜Lv.70–73｜稀有出现<br>8号道路｜空中遭遇｜Lv.70–73｜稀有出现<br>7号道路｜空中遭遇｜Lv.70–73｜稀有出现<br>12号道路（南）｜空中遭遇｜Lv.70–73｜稀有出现<br>13号道路｜空中遭遇｜Lv.70–73｜稀有出现<br>14号道路｜空中遭遇｜Lv.70–73｜稀有出现<br>15号道路｜空中遭遇｜Lv.70–73｜稀有出现<br>18号道路｜空中遭遇｜Lv.70–73｜稀有出现<br>17号道路｜空中遭遇｜Lv.70–73｜稀有出现<br>16号道路｜空中遭遇｜Lv.70–73｜稀有出现<br>19号道路｜空中遭遇｜Lv.70–73｜稀有出现<br>20号道路（东）｜空中遭遇｜Lv.70–73｜1%<br>20号道路（东）｜空中遭遇｜Lv.70–73｜稀有出现<br>20号道路（西）｜空中遭遇｜Lv.70–73｜1%<br>20号道路（西）｜空中遭遇｜Lv.70–73｜稀有出现<br>21号道路｜空中遭遇｜Lv.70–73｜稀有出现<br>23号道路｜空中遭遇｜Lv.70–73｜稀有出现<br>双子岛（地下4楼）｜固定遭遇｜Lv.60｜全能力+2</td>
        </tr>
        <tr>
            <td>145</td>
            <td><img src="https://www.serebii.net/pokemon/art/145.png"></td>
            <td>闪电鸟</td>
            <td>1号道路｜空中遭遇｜Lv.70–73｜稀有出现<br>22号道路｜空中遭遇｜Lv.70–73｜稀有出现<br>2号道路（南）｜空中遭遇｜Lv.70–73｜稀有出现<br>2号道路（北）｜空中遭遇｜Lv.70–73｜稀有出现<br>3号道路｜空中遭遇｜Lv.70–73｜稀有出现<br>4号道路（西）｜空中遭遇｜Lv.70–73｜稀有出现<br>4号道路（东）｜空中遭遇｜Lv.70–73｜稀有出现<br>24号道路｜空中遭遇｜Lv.70–73｜稀有出现<br>25号道路｜空中遭遇｜Lv.70–73｜稀有出现<br>6号道路｜空中遭遇｜Lv.70–73｜稀有出现<br>11号道路｜空中遭遇｜Lv.70–73｜稀有出现<br>9号道路｜空中遭遇｜Lv.70–73｜稀有出现<br>10号道路（北）｜空中遭遇｜Lv.70–73｜1%<br>10号道路（北）｜空中遭遇｜Lv.70–73｜稀有出现<br>10号道路（南）｜空中遭遇｜Lv.70–73｜稀有出现<br>8号道路｜空中遭遇｜Lv.70–73｜稀有出现<br>7号道路｜空中遭遇｜Lv.70–73｜稀有出现<br>12号道路（南）｜空中遭遇｜Lv.70–73｜稀有出现<br>13号道路｜空中遭遇｜Lv.70–73｜稀有出现<br>14号道路｜空中遭遇｜Lv.70–73｜稀有出现<br>15号道路｜空中遭遇｜Lv.70–73｜稀有出现<br>18号道路｜空中遭遇｜Lv.70–73｜稀有出现<br>17号道路｜空中遭遇｜Lv.70–73｜稀有出现<br>16号道路｜空中遭遇｜Lv.70–73｜稀有出现<br>19号道路｜空中遭遇｜Lv.70–73｜稀有出现<br>20号道路（东）｜空中遭遇｜Lv.70–73｜稀有出现<br>20号道路（西）｜空中遭遇｜Lv.70–73｜稀有出现<br>21号道路｜空中遭遇｜Lv.70–73｜稀有出现<br>23号道路｜空中遭遇｜Lv.70–73｜稀有出现<br>无人发电厂｜固定遭遇｜Lv.60｜全能力+2</td>
        </tr>
        <tr>
            <td>146</td>
            <td><img src="https://www.serebii.net/pokemon/art/146.png"></td>
            <td>火焰鸟</td>
            <td>1号道路｜空中遭遇｜Lv.70–73｜稀有出现<br>22号道路｜空中遭遇｜Lv.70–73｜稀有出现<br>2号道路（南）｜空中遭遇｜Lv.70–73｜稀有出现<br>2号道路（北）｜空中遭遇｜Lv.70–73｜稀有出现<br>3号道路｜空中遭遇｜Lv.70–73｜稀有出现<br>4号道路（西）｜空中遭遇｜Lv.70–73｜稀有出现<br>4号道路（东）｜空中遭遇｜Lv.70–73｜稀有出现<br>24号道路｜空中遭遇｜Lv.70–73｜稀有出现<br>25号道路｜空中遭遇｜Lv.70–73｜稀有出现<br>6号道路｜空中遭遇｜Lv.70–73｜稀有出现<br>11号道路｜空中遭遇｜Lv.70–73｜稀有出现<br>9号道路｜空中遭遇｜Lv.70–73｜稀有出现<br>10号道路（北）｜空中遭遇｜Lv.70–73｜稀有出现<br>10号道路（南）｜空中遭遇｜Lv.70–73｜稀有出现<br>8号道路｜空中遭遇｜Lv.70–73｜稀有出现<br>7号道路｜空中遭遇｜Lv.70–73｜稀有出现<br>12号道路（南）｜空中遭遇｜Lv.70–73｜稀有出现<br>13号道路｜空中遭遇｜Lv.70–73｜稀有出现<br>14号道路｜空中遭遇｜Lv.70–73｜稀有出现<br>15号道路｜空中遭遇｜Lv.70–73｜稀有出现<br>18号道路｜空中遭遇｜Lv.70–73｜稀有出现<br>17号道路｜空中遭遇｜Lv.70–73｜稀有出现<br>16号道路｜空中遭遇｜Lv.70–73｜稀有出现<br>19号道路｜空中遭遇｜Lv.70–73｜稀有出现<br>20号道路（东）｜空中遭遇｜Lv.70–73｜稀有出现<br>20号道路（西）｜空中遭遇｜Lv.70–73｜稀有出现<br>21号道路｜空中遭遇｜Lv.70–73｜稀有出现<br>23号道路｜空中遭遇｜Lv.70–73｜1%<br>23号道路｜空中遭遇｜Lv.70–73｜稀有出现<br>冠军之路（2楼）｜固定遭遇｜Lv.60｜全能力+2</td>
        </tr>
        <tr>
            <td>147</td>
            <td><img src="https://www.serebii.net/pokemon/art/147.png"></td>
            <td>迷你龙</td>
            <td>10号道路（北）｜冲浪遭遇｜Lv.42–45｜20%<br>18号道路｜冲浪遭遇｜Lv.44–47｜20%</td>
        </tr>
        <tr>
            <td>148</td>
            <td><img src="https://www.serebii.net/pokemon/art/148.png"></td>
            <td>哈克龙</td>
            <td>10号道路（北）｜冲浪遭遇｜Lv.42–45｜10%<br>18号道路｜冲浪遭遇｜Lv.44–47｜10%<br>19号道路｜冲浪遭遇｜Lv.49–52｜10%<br>23号道路｜冲浪遭遇｜Lv.60–63｜10%</td>
        </tr>
        <tr>
            <td>149</td>
            <td><img src="https://www.serebii.net/pokemon/art/149.png"></td>
            <td>快龙</td>
            <td>1号道路｜空中遭遇｜Lv.70–73｜稀有出现<br>22号道路｜空中遭遇｜Lv.70–73｜稀有出现<br>2号道路（南）｜空中遭遇｜Lv.70–73｜稀有出现<br>2号道路（北）｜空中遭遇｜Lv.70–73｜稀有出现<br>3号道路｜空中遭遇｜Lv.70–73｜稀有出现<br>4号道路（西）｜空中遭遇｜Lv.70–73｜稀有出现<br>4号道路（东）｜空中遭遇｜Lv.70–73｜稀有出现<br>24号道路｜空中遭遇｜Lv.70–73｜稀有出现<br>25号道路｜空中遭遇｜Lv.70–73｜稀有出现<br>6号道路｜空中遭遇｜Lv.70–73｜稀有出现<br>11号道路｜空中遭遇｜Lv.70–73｜稀有出现<br>9号道路｜空中遭遇｜Lv.70–73｜稀有出现<br>10号道路（北）｜空中遭遇｜Lv.70–73｜稀有出现<br>10号道路（南）｜空中遭遇｜Lv.70–73｜稀有出现<br>8号道路｜空中遭遇｜Lv.70–73｜稀有出现<br>7号道路｜空中遭遇｜Lv.70–73｜稀有出现<br>12号道路（南）｜空中遭遇｜Lv.70–73｜稀有出现<br>13号道路｜空中遭遇｜Lv.70–73｜稀有出现<br>14号道路｜空中遭遇｜Lv.70–73｜稀有出现<br>15号道路｜空中遭遇｜Lv.70–73｜稀有出现<br>18号道路｜空中遭遇｜Lv.70–73｜稀有出现<br>17号道路｜空中遭遇｜Lv.70–73｜稀有出现<br>16号道路｜空中遭遇｜Lv.70–73｜稀有出现<br>19号道路｜空中遭遇｜Lv.70–73｜10%<br>19号道路｜空中遭遇｜Lv.70–73｜稀有出现<br>20号道路（东）｜空中遭遇｜Lv.70–73｜9%<br>20号道路（东）｜空中遭遇｜Lv.70–73｜稀有出现<br>20号道路（西）｜空中遭遇｜Lv.70–73｜9%<br>20号道路（西）｜空中遭遇｜Lv.70–73｜稀有出现<br>21号道路｜空中遭遇｜Lv.70–73｜10%<br>21号道路｜空中遭遇｜Lv.70–73｜稀有出现<br>23号道路｜空中遭遇｜Lv.70–73｜稀有出现</td>
        </tr>
        <tr>
            <td>150</td>
            <td><img src="https://www.serebii.net/pokemon/art/150.png"></td>
            <td>超梦</td>
            <td>宝可梦屋（地下1楼）｜野外遭遇｜Lv.54–57｜1%<br>华蓝洞窟（地下1楼）｜固定遭遇｜Lv.80｜全能力+3</td>
        </tr>
        <tr>
            <td>151</td>
            <td><img src="https://www.serebii.net/pokemon/art/151.png"></td>
            <td>梦幻</td>
            <td>宝可梦屋（地下1楼）｜野外遭遇｜Lv.54–57｜1%</td>
        </tr>
        <tr>
            <td>808</td>
            <td><img src="https://www.serebii.net/pokemon/art/808.png"></td>
            <td>美录坦</td>
            <td>石英高原｜交换｜Lv.65｜用百变怪交换得到</td>
        </tr>
    </tbody>
</table>


<script>
let currentWayFilter = "";
let currentNumFilter = "";

function applyFilters() {
    const rows = document.querySelectorAll("#pokeTable tr");

    const numKeywords = currentNumFilter
        ? currentNumFilter.split(/[,，/|;；]+/)
        : [];

    rows.forEach(row => {
        const num = row.cells[0].innerText;
        const way = row.cells[3].innerText;

        // 方式筛选
        const wayMatch =
            currentWayFilter === "" ||
            way.includes(currentWayFilter);

        // 编号筛选
        const numMatch =
            currentNumFilter === "" ||
            numKeywords.some(k => num.includes(k));

        // 两个条件同时满足
        row.style.display = wayMatch && numMatch ? "" : "none";
    });
}

function filter(keyword) {
    currentWayFilter = keyword;
    applyFilters();
}

function real_numfilter() {
    currentNumFilter =
        document.getElementById("numfilter").value.trim();
    applyFilters();
}
function resetFilters() {
    currentWayFilter = "";
    currentNumFilter = "";

    // 清空输入框
    document.getElementById("numfilter").value = "";

    // 显示全部
    applyFilters();
}
</script>
