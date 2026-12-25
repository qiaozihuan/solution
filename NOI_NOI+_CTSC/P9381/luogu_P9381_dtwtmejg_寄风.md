## 题意
题面说的很清楚了。
## 题解
~~因为这是个大模拟，所以按照题意模拟即可。~~

做这种大模拟记得分模块写。

首先开一个结构体是传统艺能，这个结构体里存储了队员的所有信息，顺便再处理一些东西，这个对着题面写即可。

此部分代码：
```cpp
map <string , map <string , double> > add_race;//种族克制加成
double add_pos[10005];//方位加成
int l[2][100005] , r[2][10005];//左边的编号，右边的编号
double skilladd[] = {0.00 , 0.01 , 0.02 , 0.03 , 0.04 , 0.05};
double skilladdhp[] = {0.00 , 0.013 , 0.016 , 0.019 , 0.022 , 0.025};
int n , m;
double cha1a , cha1b , cha2a , cha2b;
double sum1a , sum1b , sum2a , sum2b;
int d;
const double eps = 1 - (1e-6);
inline void init(){//预处理种族克制加成
    add_race["Weak"]["Weak"] = 1;
    add_race["Weak"]["Average"] = 0.9;
    add_race["Weak"]["Strong"] = 1.1;
    add_race["Average"]["Weak"] = 1.1;
    add_race["Average"]["Average"] = 1;
    add_race["Average"]["Strong"] = 0.9;
    add_race["Strong"]["Weak"] = 0.9;
    add_race["Strong"]["Average"] = 1.1;
    add_race["Strong"]["Strong"] = 1;
    //OK
    add_pos[0] = 1.25;
    add_pos[1] = add_pos[5] = 1.00;
    add_pos[2] = add_pos[4] = 0.75;
    add_pos[3] = 0.00;
    l[0][5] = l[1][5] = 0;
    l[0][3] = l[1][3] = 5;
    l[0][1] = l[1][1] = 3;
    l[0][2] = l[1][2] = 1;
    l[0][4] = l[1][4] = 2;
    l[0][6] = l[1][6] = 4;
    r[0][5] = r[1][5] = 3;
    r[0][3] = r[1][3] = 1;
    r[0][1] = r[1][1] = 2;
    r[0][2] = r[1][2] = 4;
    r[0][4] = r[1][4] = 6;
    r[0][6] = r[1][6] = 0;
}
struct pepole{
    int group;//阵营
    string race;//种族
    int level;//等级
    int HP;//血量上限
    double attack;//基础攻击指数
    double def;//基础防御指数
    int active_attack_level;//主动技能等级
    int passive_attack_level;//被动技能等级
    int hp;//血量
    char weapon_type;//武器类型
    double weapon_attack_power;//武器攻击力
    int id;//编号
    int idd;
    pepole(){}
    double add_attack = 1;//攻击加成
    double add_def = 1;//防御加成
    double add_skill = 1;//技能加成
    bool die = 0;
    double less_hp = 0;//受Average种族主动技能影响，掉的血量占血量上限的百分之几
    int less_cnt = 0;//受Average种族主动技能影响的回合数
    inline void hp_work();
    inline void hurt(double x , pepole & from);
    inline double get_attack(pepole &tagnet , double w , int a1 , int a2);
    inline void common_attack(pepole &tagnet , int a1 , int a2);
    inline void uncommon_attack(pepole &tagnet , int a1 , int a2);
    inline void skill(pepole & tagnet);
    inline void xd();
} a[2][1005];
```

那么接下来，我们来一个一个的对着函数看。

首先，一名角色的血量变化之后，我们要处理这个变化带来的影响。

那么首先如果这个角色的血量大于血量上限就把血量变成血量上限。

接下来我们还要处理这个角色的血量为 $0$，即此角色死亡。

这个时候，我们就把他的死亡标记改为 $1$，同时被动技能失效，直接枚举队员处理变化即可。（注：这里一定要想清楚再写，我就是这里没想清调了好久。）

此部分代码：
```cpp
inline void pepole::hp_work(){
    int up = (group == 0 ? n : m);
    if(id < 1 || id > up) return ;
    if(hp > HP) hp = HP;
    if(hp <= 0){
        hp = 0;
        die = 1;
        l[group][r[group][id]] = l[group][id];
        r[group][l[group][id]] = r[group][id];
        //处理左右
        if(race == "Average"){
            int up = (group == 0 ? n : m);
            for(int i = 1;i <= up;i++){
                if(group == 0){
                    a[group][i].add_def -= min(sum1b,0.1);
                }
                else{
                    a[group][i].add_def -= min(sum2b,0.1);
                }
            }
            double bee = skilladd[passive_attack_level];
            if(group==0)sum1b-=bee;
            else sum2b-=bee;
            for(int i = 1;i <= up;i++){
                if(group == 0){
                    a[group][i].add_def += min(sum1b,0.1);
                }
                else{
                    a[group][i].add_def += min(sum2b,0.1);
                }
            }
        }
        if(race == "Strong"){
            int up = (group == 0 ? n : m);
            for(int i = 1;i <= up;i++){
                if(group == 0){
                    a[group][i].add_attack -= min(sum1a,0.1);
                }
                else{
                    a[group][i].add_attack -= min(sum2a,0.1);
                }
            }
            double bee = skilladd[passive_attack_level];
            if(group==0)sum1a-=bee;
            else sum2a-=bee;
            for(int i = 1;i <= up;i++){
                if(group == 0){
                    a[group][i].add_attack += min(sum1a,0.1);
                }
                else{
                    a[group][i].add_attack += min(sum2a,0.1);
                }
            }
        }
        //被动技能失效
    }
}
```

然后判断游戏结束的函数不难写出：
```cpp
inline int game_over(){
    int lose = -1;
    bool flag1 = 0 , flag2 = 0;
    for(int i = 1;i <= n;i++){
        if(!a[0][i].die){
            flag1 = 1;
            break;
        }
    }
    for(int i = 1;i <= m;i++){
        if(!a[1][i].die){
            flag2 = 1;
            break;
        }
    }
    if(!flag1 && flag2) lose = 0;
    if(flag1 && !flag2) lose = 1;
    return lose;
}
```

接下来，我们要处理一个角色受到伤害，这个就直接用攻击的强度除以这个人的防御指数即可。

```cpp
inline void pepole::hurt(double x , pepole &from){//受到攻击强度为x的伤害 OK
    double end_def = def * add_def , nb = x / end_def;
    int w = floor(nb);
    // if(nb - w >= eps) w++;
    hp -= w;
    hp_work();
    int up = (group == 0 ? n : m);
    if(1 <= id && id <= up)
    printf("%s %lld took %lld damage from %s %lld -> %lld/%lld\n" , (group == 0 ? "South" : "North") , id , w , (from.group == 0 ? "South" : "North") , from.id , hp , HP);
}
```

然后你会发现，题目的伤害计算不止这么简单，还要乘上一堆加成，所以还要开一个函数来算真实的攻击强度。

```cpp
inline double pepole::get_attack(pepole &tagnet , double w , int a1 , int a2){
    w *= add_skill;
    w *= add_attack;
    w *= add_race[race][tagnet.race];
    w *= add_pos[(a1 - a2 + 12) % 6];
    return w;
}
```

现在所有的辅助函数我们都实现好了，接下来实现主要的函数。

### 普通攻击
没啥难度，直接打即可。
```cpp
inline void pepole::common_attack(pepole &tagnet , int a1 , int a2){
    //a1攻击方位，a2躲闪方位
    if(tagnet.hp <= 0) return ;
    double w = attack * weapon_attack_power;
    w = get_attack(tagnet , w , a1 , a2);
    tagnet.hurt(w , *this);
    add_skill = 1;
}
```
### 特殊攻击
分武器种类讨论，处理对应伤害即可。
```cpp
inline void pepole::uncommon_attack(pepole &tagnet , int a1 , int a2){
    if(tagnet.hp <= 0) return ;
    if(weapon_type == 'B'){ 
        double w = attack * weapon_attack_power * 1.25;
        w = get_attack(tagnet , w , a1 , a2);
        tagnet.hurt(w , *this);
        add_skill = 1;
        return ;
    }
    if(weapon_type == 'G'){
        int p1 = l[tagnet.group][tagnet.id] , p2 = r[tagnet.group][tagnet.id];
        int cnt = 3;
        if(p1 < 1 || p1 > (tagnet.group == 0 ? n : m)) cnt--;
        if(p2 < 1 || p2 > (tagnet.group == 0 ? n : m)) cnt--;
        double w = attack * weapon_attack_power * 1.35 / cnt;
        double w1 , w2 , w3;
        w1 = w2 = w3 = w;
        w1 = get_attack(tagnet , w1 , a1 , a2);
        w2 = get_attack(a[tagnet.group][p1] , w2 , a1 , a2);
        w3 = get_attack(a[tagnet.group][p2] , w3 , a1 , a2);
        int count = 0;
        tagnet.hurt(w1 , *this);//error
        a[tagnet.group][p1].hurt(w2 , *this);//error
        a[tagnet.group][p2].hurt(w3 , *this);//error
        add_skill = 1;
        return ;
    }
    if(weapon_type == 'M'){
        int p1 = l[tagnet.group][tagnet.id] , p2 = r[tagnet.group][tagnet.id];
        double w1 = attack * weapon_attack_power * 1.15;
        double w2 = attack * weapon_attack_power * 0.23;
        double w3 = w2;
        w1 = get_attack(tagnet , w1 , a1 , a2);//error
        w2 = get_attack(a[tagnet.group][p1] , w2 , a1 , a2);//error
        w3 = get_attack(a[tagnet.group][p2] , w3 , a1 , a2);//error
        tagnet.hurt(w1 , *this);//error
        a[tagnet.group][p1].hurt(w2 , *this);//error
        a[tagnet.group][p2].hurt(w3 , *this);//error
        add_skill = 1;
        return ;
    }
}
```
### 技能
分技能种类讨论，施加对应效果即可。
```cpp
double skill_weak[] = {0 , 0.1 , 0.12 , 0.15 , 0.17 , 0.2};
double skill_average[] = {0 , 0.06 , 0.07 , 0.08 , 0.09 , 0.1};
double skill_strong[] = {0 , 2.1 , 2.17 , 2.24 , 2.32 , 2.4}; 
inline void pepole::skill(pepole & tagnet){
    if(tagnet.hp <= 0) return ;
    if(race == "Weak"){
        //这里也要输出！！！！！
        double nb = skill_weak[active_attack_level] * tagnet.HP;
        int w = floor(nb);
        if(tagnet.hp == tagnet.HP) return ;
        tagnet.hp += w;
        tagnet.hp_work();
        printf("%s %lld recovered +%lld hp -> %lld/%lld\n" , (tagnet.group == 0 ? "South" : "North") , tagnet.id , w , tagnet.hp , tagnet.HP);
    }
    if(race == "Average"){
        tagnet.less_hp = skill_average[active_attack_level];
        tagnet.less_cnt = 3;
    }
    if(race == "Strong"){
        tagnet.add_skill = skill_strong[active_attack_level];
    }
}
```

好了，现在我们完成了大部分函数，是时候处理队员的回合了。

这里注意分步：

1. 处理 `weak` 的被动技能。
1. 对于一次攻击，直接调用函数即可。
1. 处理 `Average` 的主动技能。

```cpp
inline void pepole::xd(){
    if(isdebug)
        cout << group << ' ' << id << endl;
    if(die){
        puts("error!");
        exit(0);
    }
    // cout << add_attack << ' ' << add_def << endl;
    int up = (group == 0 ? n : m);
    double add_ = 0;
    for(int i = 1;i <= up;i++){
        if(a[group][i].die) continue;
        if(a[group][i].race == "Weak"){
            add_ += skilladdhp[a[group][i].passive_attack_level];
        }
    }
    add_ = min(add_ , 0.05);
    if(add_){
        for(int i = 1;i <= up;i++){
            if(a[group][i].die) continue;
            double ww = a[group][i].HP * add_;
            int w = floor(ww);
            // if(ww - w >= eps) w++;
            if(a[group][i].hp == a[group][i].HP) continue;
            a[group][i].hp += w;
            a[group][i].hp_work();
            printf("%s %lld recovered +%lld hp -> %lld/%lld\n" , (group == 0 ? "South" : "North") , i , w , a[group][i].hp , a[group][i].HP);
        }
    }
    string s;
    cin >> s;
    if(s == "Basicattack"){
        get_onther();
        int tagnetid;
        cin >> tagnetid;
        get_onther();
        int a1 , a2;
        cin >> a1;
        get_onther();
        cin >> a2;
        common_attack(a[!group][tagnetid] , a1 , a2);
    }
    else if(s == "Specialattack"){
        get_onther();
        int tagnetid;
        cin >> tagnetid;
        get_onther();
        int a1 , a2;
        cin >> a1;
        get_onther();
        cin >> a2;
        uncommon_attack(a[!group][tagnetid] , a1 , a2);
    }
    else{
        get_onther();
        int tagnetid;
        cin >> tagnetid;
        int g;
        if(race == "Weak" || race == "Strong"){
            g = group;
        }
        else{
            g = !group;
        }
        printf("%s %lld applied %s skill to %s %lld\n" , (group == 0 ? "South" : "North") , id , race.c_str() , (g == 0 ? "South" : "North") , tagnetid);
        skill(a[g][tagnetid]);
    }
    int uup = (group == 0 ? m : n);
    for(int i = 1;i <= uup;i++){
        if(a[!group][i].less_cnt){
            double nb = a[!group][i].HP * a[!group][i].less_hp;
            int www = floor(nb);
            if(a[!group][i].die) continue;
            a[!group][i].hp -= www;
            a[!group][i].hp_work();
            printf("%s %lld took %lld damage from skill -> %lld/%lld\n" , (group == 1 ? "South" : "North") , i , www , a[!group][i].hp , a[!group][i].HP);
            a[!group][i].less_cnt--;
        }
    }
    printf("North: ");
    for(int i = m - 1 + m % 2;i >= 1;i -= 2){
        cout << a[1][i].hp << '/' << a[1][i].HP << ' ';
    }
    for(int i = 2;i <= m;i += 2){
        cout << a[1][i].hp << '/' << a[1][i].HP << ' ';
    }
    cout << endl;
    printf("South: ");
    for(int i = n - 1 + n % 2;i >= 1;i -= 2){
        cout << a[0][i].hp << '/' << a[0][i].HP << ' ';
    }
    for(int i = 2;i <= n;i += 2){
        cout << a[0][i].hp << '/' << a[0][i].HP << ' ';
    }
    cout << endl << endl;
}
```

现在主函数就不难写了：

```cpp
signed main(){
    // if(isdebug){
        // freopen("P9381_3.in" , "r" , stdin);
        // freopen("666.out" , "w" , stdout);
    // }
    init();
    cin >> n >> m;
    for(int i = 1;i <= n;i++){
        a[0][i].group = 0;
        cin >> a[0][i].race;
        get_onther();
        cin >> a[0][i].level;
        get_onther();
        cin >> a[0][i].HP;
        a[0][i].hp = a[0][i].HP;
        a[0][i].id = i;
        get_onther();
        cin >> a[0][i].attack;
        get_onther();
        cin >> a[0][i].def;
        get_onther();
        cin >> a[0][i].active_attack_level;
        get_onther();
        cin >> a[0][i].passive_attack_level;
        cin >> a[0][i].weapon_type;
        get_onther();
        cin >> a[0][i].weapon_attack_power;
        // debug(a[0][i]);
        if(a[0][i].race == "Average"){
            sum1b += skilladd[a[0][i].passive_attack_level];
        }
        if(a[0][i].race == "Strong"){
            sum1a += skilladd[a[0][i].passive_attack_level];
        }
    }
    for(int i = 1;i <= m;i++){
        a[1][i].group = 1;
        cin >> a[1][i].race;
        get_onther();
        cin >> a[1][i].level;
        get_onther();
        cin >> a[1][i].HP;
        a[1][i].hp = a[1][i].HP;
        a[1][i].id = i;
        get_onther();
        cin >> a[1][i].attack;
        get_onther();
        cin >> a[1][i].def;
        get_onther();
        cin >> a[1][i].active_attack_level;
        get_onther();
        cin >> a[1][i].passive_attack_level;
        cin >> a[1][i].weapon_type;
        get_onther();
        cin >> a[1][i].weapon_attack_power;
        if(a[1][i].race == "Average"){
            sum2b += skilladd[a[1][i].passive_attack_level];
        }
        if(a[1][i].race == "Strong"){
            sum2a += skilladd[a[1][i].passive_attack_level];
        }
        // debug(a[1][i]);
    }
    for(int i = 1;i <= n;i++){
        a[0][i].add_attack += min(0.1 , sum1a);
        a[0][i].add_def += min(0.1 , sum1b);
    }
    for(int i = 1;i <= m;i++){
        a[1][i].add_attack += min(0.1 , sum2a);
        a[1][i].add_def += min(0.1 , sum2b);
    }
    int t;
    cin >> t;
    for(int kkk = 1;kkk <= t;kkk++){
        if(isdebug) cout << kkk << endl;
        int id = -1 , g = !(kkk % 2);
        if(!g){
            for(int i = lstida + 1;i <= n;i++){
                if(!a[0][i].die){
                    id = i;
                    break;
                }
            }
            if(id == -1){
                for(int i = 1;i <= n;i++){
                    if(!a[0][i].die){
                        id = i;
                        break;
                    }
                }
            }
            lstida = id;
        }
        else{
            for(int i = lstidb + 1;i <= m;i++){
                if(!a[1][i].die){
                    id = i;
                    break;
                }
            }
            if(id == -1){
                for(int i = 1;i <= m;i++){
                    if(!a[1][i].die){
                        id = i;
                        break;
                    }
                }
            }
            lstidb = id;
        }
        a[g][id].xd();
    }
    int lose = game_over();
    if(lose != -1){
        string s = (lose == 0 ? "North" : "South");
        printf("Team %s won.\n" , s.c_str());
    }
}
```

然后你就发现做完了。

虽然代码长，但是真的不难写。

由于之前代码已全部放出，所以完整代码丢[这里](https://www.luogu.com.cn/paste/nyobcdcm)了。
