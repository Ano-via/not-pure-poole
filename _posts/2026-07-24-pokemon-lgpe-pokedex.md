---
layout: post
title: 精灵宝可梦Let's Go！皮卡丘／Let's Go！伊布去皮去伊图鉴
tags: [宠物小精灵, 口袋妖怪, 神奇宝贝, 宝可梦, 去皮去伊]
date: 2026-07-24 11:16 +0800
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
            <th>编号</th>
            <th>图片</th>
            <th>名称</th>
            <th>捕获方式</th>
        </tr>
    </thead>
    <tbody id="pokeTable">
        <tr>
            <td>001</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/001.png"></td>
            <td>妙蛙种子</td>
            <td>常磐森林；华蓝市NPC赠送，抓满30只（不限种类）</td>
        </tr>
        <tr>
            <td>002</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/002.png"></td>
            <td>妙蛙草</td>
            <td>Lv.16 进化</td>
        </tr>
        <tr>
            <td>003</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/003.png"></td>
            <td>妙蛙花</td>
            <td>Lv.32 进化</td>
        </tr>
        <tr>
            <td>004</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/004.png"></td>
            <td>小火龙</td>
            <td>3、4号道路；岩山隧道；24号道路NPC赠送，抓满50只（不限种类）</td>
        </tr>
        <tr>
            <td>005</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/005.png"></td>
            <td>火恐龙</td>
            <td>Lv.16 进化</td>
        </tr>
        <tr>
            <td>006</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/006.png"></td>
            <td>喷火龙</td>
            <td>全道路空中；Lv.36 进化</td>
        </tr>
        <tr>
            <td>007</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/007.png"></td>
            <td>杰尼龟</td>
            <td>24、25号道路；双子岛；枯叶市NPC赠送，抓满60只（不限种类）</td>
        </tr>
        <tr>
            <td>008</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/008.png"></td>
            <td>卡咪龟</td>
            <td>Lv.16 进化</td>
        </tr>
        <tr>
            <td>009</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/009.png"></td>
            <td>水箭龟</td>
            <td>Lv.36 进化</td>
        </tr>
        <tr>
            <td>010</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/010.png"></td>
            <td>绿毛虫</td>
            <td>2号道路；常磐森林</td>
        </tr>
        <tr>
            <td>011</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/011.png"></td>
            <td>铁甲蛹</td>
            <td>常磐森林；Lv.7 进化</td>
        </tr>
        <tr>
            <td>012</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/012.png"></td>
            <td>巴大蝶</td>
            <td>常磐森林（皮卡丘版限定<span class="mod1">，Mod移除版本限制后双版本均可捕捉</span>）；Lv.10 进化</td>
        </tr>
        <tr>
            <td>013</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/013.png"></td>
            <td>独角虫</td>
            <td>2号道路；常磐森林</td>
        </tr>
        <tr>
            <td>014</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/014.png"></td>
            <td>铁壳蛹</td>
            <td>常磐森林；Lv.7 进化</td>
        </tr>
        <tr>
            <td>015</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/015.png"></td>
            <td>大针蜂</td>
            <td>常磐森林（伊布版限定<span class="mod1">，Mod移除版本限制，常磐森林野生1%</span>）；Lv.10 进化</td>
        </tr>
        <tr>
            <td>016</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/016.png"></td>
            <td>波波</td>
            <td>全道路草丛、空中；常磐森林<span class="mod1">（Mod新增各城镇空中Encounter 60%）</span></td>
        </tr>
        <tr>
            <td>017</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/017.png"></td>
            <td>比比鸟</td>
            <td>5-8号道路、11-18号道路；全道路空中<span class="mod1">（Mod新增各城镇空中Encounter 35%）</span>；Lv.18 进化</td>
        </tr>
        <tr>
            <td>018</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/018.png"></td>
            <td>大比鸟</td>
            <td>全道路空中<span class="mod1">（Mod新增各城镇空中Encounter 5%）</span>；Lv.36 进化</td>
        </tr>
        <tr>
            <td>019</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/019.png"></td>
            <td>小拉达</td>
            <td>1-11号道路、16、17、18、21、22号道路；宝可梦屋</td>
        </tr>
        <tr>
            <td>019-A</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/019-a.png"></td>
            <td>小拉达（阿罗拉的样子）</td>
            <td>华蓝市宝可梦中心NPC交换<span class="mod1">（Mod支持野生阿罗拉形态出现）</span></td>
        </tr>
        <tr>
            <td>020</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/020.png"></td>
            <td>拉达</td>
            <td>7-11号道路、16、17、18、21、22号道路；宝可梦屋；Lv.20 进化</td>
        </tr>
        <tr>
            <td>020-A</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/020-a.png"></td>
            <td>拉达（阿罗拉的样子）</td>
            <td>Lv.20 进化<span class="mod1">（Mod支持野生阿罗拉形态出现）</span></td>
        </tr>
        <tr>
            <td>021</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/021.png"></td>
            <td>烈雀</td>
            <td>3、4、9、10、22、23号道路、空中</td>
        </tr>
        <tr>
            <td>022</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/022.png"></td>
            <td>大嘴雀</td>
            <td>9、10、23号道路；3、4、9、10、22、23号道路空中；Lv.20 进化</td>
        </tr>
        <tr>
            <td>023</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/023.png"></td>
            <td>阿柏蛇</td>
            <td>3、4号道路（伊布版限定<span class="mod1">，Mod移除版本限制，3号道路40%、4号道路20%双版本通用</span>）</td>
        </tr>
        <tr>
            <td>024</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/024.png"></td>
            <td>阿柏怪</td>
            <td>Lv.22 进化</td>
        </tr>
        <tr>
            <td>025</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/025.png"></td>
            <td>皮卡丘</td>
            <td>最初的伙伴（皮卡丘版限定）；常磐森林</td>
        </tr>
        <tr>
            <td>026</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/026.png"></td>
            <td>雷丘</td>
            <td>使用雷之石进化</td>
        </tr>
        <tr>
            <td>026-A</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/026-a.png"></td>
            <td>雷丘（阿罗拉的样子）</td>
            <td>金黄市宝可梦中心内NPC交换<span class="mod1">（Mod支持野生阿罗拉形态出现）</span></td>
        </tr>
        <tr>
            <td>027</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/027.png"></td>
            <td>穿山鼠</td>
            <td>3、4号道路（皮卡丘版限定<span class="mod1">，Mod移除版本限制，3号道路20%、4号道路35%双版本通用</span>）</td>
        </tr>
        <tr>
            <td>027-A</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/027-a.png"></td>
            <td>穿山鼠（阿罗拉的样子）</td>
            <td>玉虹市宝可梦中心内NPC交换（皮卡丘版限定<span class="mod1">，Mod移除版本限制并支持野生阿罗拉形态</span>）</td>
        </tr>
        <tr>
            <td>028</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/028.png"></td>
            <td>穿山王</td>
            <td>Lv.22 进化</td>
        </tr>
        <tr>
            <td>028-A</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/028-a.png"></td>
            <td>穿山王（阿罗拉的样子）</td>
            <td>使用冰之石进化<span class="mod1">（Mod支持野生阿罗拉形态出现）</span></td>
        </tr>
        <tr>
            <td>029</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/029.png"></td>
            <td>尼多兰</td>
            <td>9、10、22、23号道路</td>
        </tr>
        <tr>
            <td>030</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/030.png"></td>
            <td>尼多娜</td>
            <td>9、10、23号道路；Lv.16 进化</td>
        </tr>
        <tr>
            <td>031</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/031.png"></td>
            <td>尼多后</td>
            <td>23号道路；使用月之石进化</td>
        </tr>
        <tr>
            <td>032</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/032.png"></td>
            <td>尼多朗</td>
            <td>9、10、22、23号道路</td>
        </tr>
        <tr>
            <td>033</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/033.png"></td>
            <td>尼多力诺</td>
            <td>9、10、23号道路；Lv.16 进化</td>
        </tr>
        <tr>
            <td>034</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/034.png"></td>
            <td>尼多王</td>
            <td>23号道路；使用月之石进化</td>
        </tr>
        <tr>
            <td>035</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/035.png"></td>
            <td>皮皮</td>
            <td>月见山</td>
        </tr>
        <tr>
            <td>036</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/036.png"></td>
            <td>皮可西</td>
            <td>月见山；使用月之石进化</td>
        </tr>
        <tr>
            <td>037</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/037.png"></td>
            <td>六尾</td>
            <td>5、6、7、8号道路（伊布版限定<span class="mod1">，Mod移除版本限制，5/6号道路20%、7号道路15%、8号道路19%双版本通用</span>）</td>
        </tr>
        <tr>
            <td>037-A</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/037-a.png"></td>
            <td>六尾（阿罗拉的样子）</td>
            <td>玉虹市宝可梦中心内NPC交换（伊布版限定<span class="mod1">，Mod移除版本限制并支持野生阿罗拉形态</span>）</td>
        </tr>
        <tr>
            <td>038</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/038.png"></td>
            <td>九尾</td>
            <td>7、8号道路（伊布版限定<span class="mod1">，Mod移除版本限制，8号道路1%双版本通用</span>）；使用火之石进化</td>
        </tr>
        <tr>
            <td>038-A</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/038-a.png"></td>
            <td>九尾（阿罗拉的样子）</td>
            <td>使用冰之石进化<span class="mod1">（Mod支持野生阿罗拉形态出现）</span></td>
        </tr>
        <tr>
            <td>039</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/039.png"></td>
            <td>胖丁</td>
            <td>5、6、7、8号道路</td>
        </tr>
        <tr>
            <td>040</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/040.png"></td>
            <td>胖可丁</td>
            <td>使用月之石进化</td>
        </tr>
        <tr>
            <td>041</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/041.png"></td>
            <td>超音蝠</td>
            <td>地鼠洞穴；月见山；华蓝洞窟；岩山隧道；宝可梦塔；双子岛；冠军之路</td>
        </tr>
        <tr>
            <td>042</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/042.png"></td>
            <td>大嘴蝠</td>
            <td>华蓝洞窟；岩山隧道；宝可梦塔；双子岛；冠军之路；Lv.22 进化</td>
        </tr>
        <tr>
            <td>043</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/043.png"></td>
            <td>走路草</td>
            <td>1、2、12-15、21、24、25号道路、常磐森林（皮卡丘版限定<span class="mod1">，Mod移除版本限制，2号道路15-20%、常磐森林10%等双版本通用</span>）</td>
        </tr>
        <tr>
            <td>044</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/044.png"></td>
            <td>臭臭花</td>
            <td>12-15、21号道路（皮卡丘版限定<span class="mod1">，Mod移除版本限制，12-15号道路15%、21号道路10%、25号道路20%双版本通用</span>）；Lv.21 进化</td>
        </tr>
        <tr>
            <td>045</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/045.png"></td>
            <td>霸王花</td>
            <td>21号道路（皮卡丘版限定<span class="mod1">，Mod移除版本限制后双版本通用</span>）；使用叶之石进化</td>
        </tr>
        <tr>
            <td>046</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/046.png"></td>
            <td>派拉斯</td>
            <td>月见山</td>
        </tr>
        <tr>
            <td>047</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/047.png"></td>
            <td>派拉斯特</td>
            <td>Lv.24 进化</td>
        </tr>
        <tr>
            <td>048</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/048.png"></td>
            <td>毛球</td>
            <td>14、15、24、25号道路</td>
        </tr>
        <tr>
            <td>049</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/049.png"></td>
            <td>摩鲁蛾</td>
            <td>14、15号道路；Lv.31 进化</td>
        </tr>
        <tr>
            <td>050</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/050.png"></td>
            <td>地鼠</td>
            <td>地鼠洞穴</td>
        </tr>
        <tr>
            <td>050-A</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/050-a.png"></td>
            <td>地鼠（阿罗拉的样子）</td>
            <td>紫苑镇宝可梦中心内NPC交换<span class="mod1">（Mod支持野生阿罗拉形态出现）</span></td>
        </tr>
        <tr>
            <td>051</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/051.png"></td>
            <td>三地鼠</td>
            <td>地鼠洞穴；Lv.26 进化</td>
        </tr>
        <tr>
            <td>051-A</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/051-a.png"></td>
            <td>三地鼠（阿罗拉的样子）</td>
            <td>Lv.26 进化<span class="mod1">（Mod支持野生阿罗拉形态出现）</span></td>
        </tr>
        <tr>
            <td>052</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/052.png"></td>
            <td>喵喵</td>
            <td>24、25号道路（伊布版限定<span class="mod1">，Mod移除版本限制，24、25号道路20%双版本通用</span>）</td>
        </tr>
        <tr>
            <td>052-A</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/052-a.png"></td>
            <td>喵喵（阿罗拉的样子）</td>
            <td>红莲镇宝可梦中心内NPC交换（伊布版限定<span class="mod1">，Mod移除版本限制并支持野生阿罗拉形态</span>）</td>
        </tr>
        <tr>
            <td>053</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/053.png"></td>
            <td>猫老大</td>
            <td>抓5只卡蒂狗给枯叶市NPC看后给予（皮卡丘版限定<span class="mod1">，Mod移除版本限制</span>）；Lv.28 进化</td>
        </tr>
        <tr>
            <td>053-A</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/053-a.png"></td>
            <td>猫老大（阿罗拉的样子）</td>
            <td>Lv.28 进化<span class="mod1">（Mod支持野生阿罗拉形态出现）</span></td>
        </tr>
        <tr>
            <td>054</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/054.png"></td>
            <td>可达鸭</td>
            <td>4、5、6、17、24、25号道路；华蓝洞窟</td>
        </tr>
        <tr>
            <td>055</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/055.png"></td>
            <td>哥达鸭</td>
            <td>华蓝洞窟；Lv.33 进化</td>
        </tr>
        <tr>
            <td>056</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/056.png"></td>
            <td>猴怪</td>
            <td>3、4号道路（皮卡丘版限定<span class="mod1">，Mod移除版本限制，4号道路40%双版本通用</span>）</td>
        </tr>
        <tr>
            <td>057</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/057.png"></td>
            <td>火暴猴</td>
            <td>Lv.28 进化</td>
        </tr>
        <tr>
            <td>058</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/058.png"></td>
            <td>卡蒂狗</td>
            <td>5、6、7、8号道路（皮卡丘版限定<span class="mod1">，Mod移除版本限制，5/6号道路20%、7号道路19%、8号道路15%双版本通用</span>）</td>
        </tr>
        <tr>
            <td>059</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/059.png"></td>
            <td>风速狗</td>
            <td>7、8号道路（皮卡丘版限定<span class="mod1">，Mod移除版本限制，7号道路1%双版本通用</span>）；抓5只喵喵给枯叶市NPC看后给予（伊布版限定）；使用火之石进化</td>
        </tr>
        <tr>
            <td>060</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/060.png"></td>
            <td>蚊香蝌蚪</td>
            <td>22、23、25号道路；华蓝洞窟</td>
        </tr>
        <tr>
            <td>061</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/061.png"></td>
            <td>蚊香君</td>
            <td>22、23、25号道路；华蓝洞窟；Lv.25 进化</td>
        </tr>
        <tr>
            <td>062</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/062.png"></td>
            <td>蚊香泳士</td>
            <td>华蓝洞窟；使用水之石进化</td>
        </tr>
        <tr>
            <td>063</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/063.png"></td>
            <td>凯西</td>
            <td>5、6、7、8号道路</td>
        </tr>
        <tr>
            <td>064</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/064.png"></td>
            <td>勇基拉</td>
            <td>7、8号道路；Lv.16 进化</td>
        </tr>
        <tr>
            <td>065</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/065.png"></td>
            <td>胡地</td>
            <td>通信交换</td>
        </tr>
        <tr>
            <td>066</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/066.png"></td>
            <td>腕力</td>
            <td>岩山隧道；冠军之路</td>
        </tr>
        <tr>
            <td>067</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/067.png"></td>
            <td>豪力</td>
            <td>冠军之路；Lv.28 进化</td>
        </tr>
        <tr>
            <td>068</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/068.png"></td>
            <td>怪力</td>
            <td>通信交换</td>
        </tr>
        <tr>
            <td>069</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/069.png"></td>
            <td>喇叭芽</td>
            <td>1、2、12-15、21、24、25号道路、常磐森林（伊布版限定<span class="mod1">，Mod移除版本限制，2号道路15-20%、25号道路20%、常磐森林10%等双版本通用</span>）</td>
        </tr>
        <tr>
            <td>070</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/070.png"></td>
            <td>口呆花</td>
            <td>12-15、21号道路（伊布版限定<span class="mod1">，Mod移除版本限制，12-15号道路15%、21号道路14%双版本通用</span>）；Lv.21 进化</td>
        </tr>
        <tr>
            <td>071</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/071.png"></td>
            <td>大食花</td>
            <td>21号道路（伊布版限定<span class="mod1">，Mod移除版本限制，21号道路1%双版本通用</span>）；使用叶之石进化</td>
        </tr>
        <tr>
            <td>072</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/072.png"></td>
            <td>玛瑙水母</td>
            <td>4、10、12、13、18-21、24号道路（水面）；双子岛（水面）</td>
        </tr>
        <tr>
            <td>073</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/073.png"></td>
            <td>毒刺水母</td>
            <td>4、10、12、13、18-21、24号道路（水面）；双子岛（水面）；Lv.30 进化</td>
        </tr>
        <tr>
            <td>074</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/074.png"></td>
            <td>小拳石</td>
            <td>月见山；华蓝洞窟；岩山隧道；冠军之路</td>
        </tr>
        <tr>
            <td>074-A</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/074-a.png"></td>
            <td>小拳石（阿罗拉的样子）</td>
            <td>枯叶市宝可梦中心内NPC交换<span class="mod1">（Mod支持野生阿罗拉形态出现）</span></td>
        </tr>
        <tr>
            <td>075</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/075.png"></td>
            <td>隆隆石</td>
            <td>华蓝洞窟；岩山隧道；冠军之路；Lv.25 进化</td>
        </tr>
        <tr>
            <td>075-A</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/075-a.png"></td>
            <td>隆隆石（阿罗拉的样子）</td>
            <td>Lv.25 进化<span class="mod1">（Mod支持野生阿罗拉形态出现）</span></td>
        </tr>
        <tr>
            <td>076</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/076.png"></td>
            <td>隆隆岩</td>
            <td>通信交换</td>
        </tr>
        <tr>
            <td>076-A</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/076-a.png"></td>
            <td>隆隆岩（阿罗拉的样子）</td>
            <td>通信交换<span class="mod1">（Mod支持野生阿罗拉形态出现）</span></td>
        </tr>
        <tr>
            <td>077</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/077.png"></td>
            <td>小火马</td>
            <td>17号道路</td>
        </tr>
        <tr>
            <td>078</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/078.png"></td>
            <td>烈焰马</td>
            <td>17号道路；Lv.40 进化</td>
        </tr>
        <tr>
            <td>079</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/079.png"></td>
            <td>呆呆兽</td>
            <td>双子岛</td>
        </tr>
        <tr>
            <td>080</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/080.png"></td>
            <td>呆壳兽</td>
            <td>双子岛；Lv.37 进化</td>
        </tr>
        <tr>
            <td>081</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/081.png"></td>
            <td>小磁怪</td>
            <td>无人发电厂</td>
        </tr>
        <tr>
            <td>082</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/082.png"></td>
            <td>三合一磁怪</td>
            <td>无人发电厂；Lv.30 进化</td>
        </tr>
        <tr>
            <td>083</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/083.png"></td>
            <td>大葱鸭</td>
            <td>12、13号道路</td>
        </tr>
        <tr>
            <td>084</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/084.png"></td>
            <td>嘟嘟</td>
            <td>16、17、18号道路</td>
        </tr>
        <tr>
            <td>085</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/085.png"></td>
            <td>嘟嘟利</td>
            <td>16、17、18号道路；Lv.31 进化</td>
        </tr>
        <tr>
            <td>086</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/086.png"></td>
            <td>小海狮</td>
            <td>双子岛</td>
        </tr>
        <tr>
            <td>087</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/087.png"></td>
            <td>白海狮</td>
            <td>双子岛；Lv.34 进化</td>
        </tr>
        <tr>
            <td>088</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/088.png"></td>
            <td>臭泥</td>
            <td>无人发电厂、宝可梦屋（皮卡丘版限定<span class="mod1">，Mod移除版本限制，宝可梦屋20-40%双版本通用</span>）</td>
        </tr>
        <tr>
            <td>088-A</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/088-a.png"></td>
            <td>臭泥（阿罗拉的样子）</td>
            <td>红莲镇宝可梦中心内NPC交换（皮卡丘版限定<span class="mod1">，Mod移除版本限制并支持野生阿罗拉形态</span>）</td>
        </tr>
        <tr>
            <td>089</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/089.png"></td>
            <td>臭臭泥</td>
            <td>无人发电厂、宝可梦屋（皮卡丘版限定<span class="mod1">，Mod移除版本限制，无人发电厂5%、宝可梦屋5-10%双版本通用</span>）；Lv.38 进化</td>
        </tr>
        <tr>
            <td>089-A</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/089-a.png"></td>
            <td>臭臭泥（阿罗拉的样子）</td>
            <td>Lv.38 进化<span class="mod1">（Mod支持野生阿罗拉形态出现）</span></td>
        </tr>
        <tr>
            <td>090</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/090.png"></td>
            <td>大舌贝</td>
            <td>双子岛</td>
        </tr>
        <tr>
            <td>091</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/091.png"></td>
            <td>刺甲贝</td>
            <td>双子岛；使用水之石进化</td>
        </tr>
        <tr>
            <td>092</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/092.png"></td>
            <td>鬼斯</td>
            <td>宝可梦塔</td>
        </tr>
        <tr>
            <td>093</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/093.png"></td>
            <td>鬼斯通</td>
            <td>宝可梦塔；Lv.25 进化</td>
        </tr>
        <tr>
            <td>094</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/094.png"></td>
            <td>耿鬼</td>
            <td>通信交换</td>
        </tr>
        <tr>
            <td>095</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/095.png"></td>
            <td>大岩蛇</td>
            <td>月见山；岩山隧道；冠军之路</td>
        </tr>
        <tr>
            <td>096</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/096.png"></td>
            <td>催眠貘</td>
            <td>11号道路</td>
        </tr>
        <tr>
            <td>097</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/097.png"></td>
            <td>引梦貘人</td>
            <td>Lv.26 进化</td>
        </tr>
        <tr>
            <td>098</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/098.png"></td>
            <td>大钳蟹</td>
            <td>10、12、13号道路</td>
        </tr>
        <tr>
            <td>099</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/099.png"></td>
            <td>巨钳蟹</td>
            <td>12、13号道路；Lv.28 进化</td>
        </tr>
        <tr>
            <td>100</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/100.png"></td>
            <td>霹雳电球</td>
            <td>无人发电厂</td>
        </tr>
        <tr>
            <td>101</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/101.png"></td>
            <td>顽皮雷弹</td>
            <td>无人发电厂；Lv.30 进化</td>
        </tr>
        <tr>
            <td>102</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/102.png"></td>
            <td>蛋蛋</td>
            <td>23号道路</td>
        </tr>
        <tr>
            <td>103</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/103.png"></td>
            <td>椰蛋树</td>
            <td>23号道路；使用叶之石进化</td>
        </tr>
        <tr>
            <td>103-A</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/103-a.png"></td>
            <td>椰蛋树（阿罗拉的样子）</td>
            <td>石英高原宝可梦中心内NPC交换<span class="mod1">（Mod支持野生阿罗拉形态出现）</span></td>
        </tr>
        <tr>
            <td>104</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/104.png"></td>
            <td>卡拉卡拉</td>
            <td>岩山隧道；宝可梦塔</td>
        </tr>
        <tr>
            <td>105</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/105.png"></td>
            <td>嘎啦嘎啦</td>
            <td>Lv.28 进化</td>
        </tr>
        <tr>
            <td>105-A</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/105-a.png"></td>
            <td>嘎啦嘎啦（阿罗拉的样子）</td>
            <td>浅红市宝可梦中心内NPC交换<span class="mod1">（Mod支持野生阿罗拉形态出现）</span></td>
        </tr>
        <tr>
            <td>106</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/106.png"></td>
            <td>飞腿郎</td>
            <td>冠军之路；金黄市格斗道场NPC 2选1<span class="mod1">（Mod将其加入野生宝可梦刷新池）</span></td>
        </tr>
        <tr>
            <td>107</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/107.png"></td>
            <td>快拳郎</td>
            <td>冠军之路；金黄市格斗道场NPC 2选1<span class="mod1">（Mod将其加入野生宝可梦刷新池）</span></td>
        </tr>
        <tr>
            <td>108</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/108.png"></td>
            <td>大舌头</td>
            <td>华蓝洞窟</td>
        </tr>
        <tr>
            <td>109</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/109.png"></td>
            <td>瓦斯弹</td>
            <td>宝可梦屋（伊布版限定<span class="mod1">，Mod移除版本限制，宝可梦屋20-40%、无人发电厂25%双版本通用</span>）</td>
        </tr>
        <tr>
            <td>110</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/110.png"></td>
            <td>双弹瓦斯</td>
            <td>宝可梦屋（伊布版限定<span class="mod1">，Mod移除版本限制，宝可梦屋5%双版本通用</span>）；Lv.35 进化</td>
        </tr>
        <tr>
            <td>111</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/111.png"></td>
            <td>独角犀牛</td>
            <td>华蓝洞窟；岩山隧道；冠军之路</td>
        </tr>
        <tr>
            <td>112</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/112.png"></td>
            <td>钻角犀兽</td>
            <td>华蓝洞窟；冠军之路；Lv.42 进化</td>
        </tr>
        <tr>
            <td>113</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/113.png"></td>
            <td>吉利蛋</td>
            <td>5、6、8-18、21、23号道路；地鼠洞穴；月见山；华蓝洞窟；宝可梦塔；无人发电厂；宝可梦屋；冠军之路</td>
        </tr>
        <tr>
            <td>114</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/114.png"></td>
            <td>蔓藤怪</td>
            <td>21号道路</td>
        </tr>
        <tr>
            <td>115</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/115.png"></td>
            <td>袋兽</td>
            <td>岩山隧道</td>
        </tr>
        <tr>
            <td>116</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/116.png"></td>
            <td>墨海马</td>
            <td>12、13号道路（水面）<span class="mod1">（Mod新增11号道路水面30%）</span></td>
        </tr>
        <tr>
            <td>117</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/117.png"></td>
            <td>海刺龙</td>
            <td>12、13号道路（水面）<span class="mod1">（Mod新增11号道路水面5%）</span>；Lv.32 进化</td>
        </tr>
        <tr>
            <td>118</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/118.png"></td>
            <td>角金鱼</td>
            <td>6号道路（水面）</td>
        </tr>
        <tr>
            <td>119</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/119.png"></td>
            <td>金鱼王</td>
            <td>6号道路（水面）；Lv.33 进化</td>
        </tr>
        <tr>
            <td>120</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/120.png"></td>
            <td>海星星</td>
            <td>18、19、21号道路（水面）</td>
        </tr>
        <tr>
            <td>121</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/121.png"></td>
            <td>宝石海星</td>
            <td>18、19、21号道路（水面）；使用水之石进化</td>
        </tr>
        <tr>
            <td>122</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/122.png"></td>
            <td>魔墙人偶</td>
            <td>11号道路</td>
        </tr>
        <tr>
            <td>123</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/123.png"></td>
            <td>飞天螳螂</td>
            <td>14、15号道路（皮卡丘版限定<span class="mod1">，Mod移除版本限制，15号道路1%双版本通用</span>）</td>
        </tr>
        <tr>
            <td>124</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/124.png"></td>
            <td>迷唇姐</td>
            <td>双子岛</td>
        </tr>
        <tr>
            <td>125</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/125.png"></td>
            <td>电击兽</td>
            <td>无人发电厂</td>
        </tr>
        <tr>
            <td>126</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/126.png"></td>
            <td>鸭嘴火兽</td>
            <td>宝可梦屋</td>
        </tr>
        <tr>
            <td>127</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/127.png"></td>
            <td>凯罗斯</td>
            <td>14、15号道路（伊布版限定<span class="mod1">，Mod移除版本限制，14号道路1%双版本通用</span>）</td>
        </tr>
        <tr>
            <td>128</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/128.png"></td>
            <td>肯泰罗</td>
            <td>14、15号道路</td>
        </tr>
        <tr>
            <td>129</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/129.png"></td>
            <td>鲤鱼王</td>
            <td>4、10、12、13、18-25号道路（水面）；华蓝洞窟（水面）；双子岛（水面）；4号道路宝可梦中心内找NPC购买（500元）</td>
        </tr>
        <tr>
            <td>130</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/130.png"></td>
            <td>暴鲤龙</td>
            <td>20号水路（水面）；Lv.20 进化</td>
        </tr>
        <tr>
            <td>131</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/131.png"></td>
            <td>拉普拉斯</td>
            <td>19、20号水路（水面）；西尔佛公司7F穿西装的男性NPC赠与</td>
        </tr>
        <tr>
            <td>132</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/132.png"></td>
            <td>百变怪</td>
            <td>华蓝洞窟；宝可梦屋</td>
        </tr>
        <tr>
            <td>133</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/133.png"></td>
            <td>伊布</td>
            <td>最初的伙伴（伊布版限定）；17号道路</td>
        </tr>
        <tr>
            <td>134</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/134.png"></td>
            <td>水伊布</td>
            <td>使用水之石进化</td>
        </tr>
        <tr>
            <td>135</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/135.png"></td>
            <td>雷伊布</td>
            <td>使用雷之石进化</td>
        </tr>
        <tr>
            <td>136</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/136.png"></td>
            <td>火伊布</td>
            <td>使用火之石进化</td>
        </tr>
        <tr>
            <td>137</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/137.png"></td>
            <td>多边兽</td>
            <td>7号道路；金黄市NPC赠与<span class="mod1">（Mod将其加入野生宝可梦刷新池）</span></td>
        </tr>
        <tr>
            <td>138</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/138.png"></td>
            <td>菊石兽</td>
            <td>月见山2选1；华蓝洞窟；至化石研究所复活<span class="mod1">（Mod将其加入野生宝可梦刷新池）</span></td>
        </tr>
        <tr>
            <td>139</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/139.png"></td>
            <td>多刺菊石兽</td>
            <td>Lv.40 进化</td>
        </tr>
        <tr>
            <td>140</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/140.png"></td>
            <td>化石盔</td>
            <td>月见山2选1；华蓝洞窟；取得化石至红莲镇化石研究所复活<span class="mod1">（Mod将其加入野生宝可梦刷新池）</span></td>
        </tr>
        <tr>
            <td>141</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/141.png"></td>
            <td>镰刀盔</td>
            <td>Lv.40 进化</td>
        </tr>
        <tr>
            <td>142</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/142.png"></td>
            <td>化石翼龙</td>
            <td>深灰市博物馆；华蓝洞窟；取得化石至红莲镇化石研究所复活<span class="mod1">（Mod将其加入野生宝可梦刷新池）</span></td>
        </tr>
        <tr>
            <td>143</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/143.png"></td>
            <td>卡比兽</td>
            <td>12、16号道路（定点）；华蓝洞窟</td>
        </tr>
        <tr>
            <td>144</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/144.png"></td>
            <td>急冻鸟</td>
            <td>双子岛B4F（定点）；全道路空中</td>
        </tr>
        <tr>
            <td>145</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/145.png"></td>
            <td>闪电鸟</td>
            <td>无人发电厂（定点）；全道路空中</td>
        </tr>
        <tr>
            <td>146</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/146.png"></td>
            <td>火焰鸟</td>
            <td>冠军之路（定点）；全道路空中</td>
        </tr>
        <tr>
            <td>147</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/147.png"></td>
            <td>迷你龙</td>
            <td>10号道路（水面）</td>
        </tr>
        <tr>
            <td>148</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/148.png"></td>
            <td>哈克龙</td>
            <td>10号道路（水面）；Lv.30 进化</td>
        </tr>
        <tr>
            <td>149</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/149.png"></td>
            <td>快龙</td>
            <td>全道路空中；Lv.55 进化</td>
        </tr>
        <tr>
            <td>150</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/150.png"></td>
            <td>超梦</td>
            <td>华蓝洞窟最深处（定点）</td>
        </tr>
        <tr>
            <td>151</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/151.png"></td>
            <td>梦幻</td>
            <td>配佈：精灵球Plus<span class="mod1">（Mod新增：宝可梦屋野生Encounter 1%，Lv.39-44）</span></td>
        </tr>
        <tr>
            <td>152</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/808.png"></td>
            <td>美录坦</td>
            <td>Pokémon GO：神秘盒子、特殊调查<span class="mod1">（Mod支持野生美录坦出现）</span></td>
        </tr>
        <tr>
            <td>153</td>
            <td><img src="https://www.serebii.net/swordshield/pokemon/809.png"></td>
            <td>美录梅塔</td>
            <td>Pokémon GO：集满400颗糖果进化后传送至GO Park</td>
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
