[题目链接](https://www.luogu.com.cn/problem/P7610)

## 存储结构
整道题的概念很多，用**结构体**肯定是较好的选择。  
一个表示每个**角色**，一个表示**团队**。  
团队结构体中，$\text{bonus}_{i, 0}$ 表示第 $i$ 个回合的法力值增益，$\text{bonus}_{i, 1}$ 表示攻击力增益，$\text{bonus}_{i, 2}$ 表示防御力增益。

```cpp
struct Race // 角色
{
	int max_hp, hp;			  // 血量，血量上限
	int max_mp, mp;			  // 法力值，法力值上限
	int f_atk, s_atk;		  // 基础攻击力，攻击力增益
	int f_def, s_def;		  // 基础防御力，防御力增益
	int talent, t_x, t_y;	  // 天赋，天赋参数
	int skill, s_x, s_y, s_z; // 技能，技能参数
	int p, id;				  // 优先攻击目标，所属阵营
	bool die;				  // 是否死亡
	int pr[11];				  // 优先攻击顺序
    void cg_hp(int c)         // 更改血量
	{
		hp = Min(hp + c, max_hp);
		hp = Max(0, hp);
		return;
	}
	void cg_mp(int c)         // 更改法力值
	{
		mp = Min(mp + c, max_mp);
		mp = Max(0, mp);
		return;
	}
};
struct Team // 团队
{
	Race ra[11];				  // 团队角色
	int num, id, bonus[43334][4]; // 队伍剩余人数，编号，buff 增益
} t[3];

```
## 准备阶段
读入每个角色的血量上限，法力上限等信息。
```cpp
void input(){			  // 输入角色信息
    scanf("%d%d%d%d", &max_hp, &max_mp, &f_atk, &f_def);
    hp = max_hp, mp = 0, die = 0, s_atk = 0, s_def = 0;
    L(i, 1, n)
        scanf("%d", pr + i);
    scanf("%d%d%d", &talent, &t_x, &t_y);
    scanf("%d%d%d%d", &skill, &s_x, &s_y, &s_z);
}
```
```cpp
void in(){					  // 输入队伍信息
    memset(bonus, 0, sizeof bonus), num = n;
    L(i, 1, n)
    ra[i].input(), ra[i].id = id;
    return;
}
```
```cpp
void input(){
    scanf("%d", &n);
    t[1].id = 1, t[1].in();
    t[2].id = 2, t[2].in();
}
```
## 游戏阶段
游戏阶段是本题的重头戏，坑点众多。下面将会详细讲述。
天赋的效果就穿插在每个阶段。
### 游戏框架
这一段比较简单，因为大部分的功能都封装在了函数中，读懂题意就好了。
```cpp
while (roud <= Round){					        // 回合
    // Alice 回合
    pfgt(t[1], t[2]);                   //处理攻击者、优先攻击目标
    if (sr.skill >= 0) sfgt(t[1], t[2]);//发动技能
    else ofgt(t[1], t[2]);              //发动攻击
    L(i, 1, n) {                        //回蓝、回雪
        if (t[1].ra[i].talent == 3)     //天赋：心胜于物
            t[1].ra[i].cg_hp(t[1].ra[i].t_x), t[1].ra[i].cg_mp(t[1].ra[i].t_y);
        t[1].ra[i].cg_mp(t[1].bonus[roud][0] + 1);
    }
    // Bob回合
    pfgt(t[2], t[1]);
    if (sr.skill >= 0) sfgt(t[2], t[1]);
    else ofgt(t[2], t[1]);
    L(i, 1, n)
    {
      if (t[2].ra[i].talent == 3)
        t[2].ra[i].cg_hp(t[2].ra[i].t_x), t[2].ra[i].cg_mp(t[2].ra[i].t_y);
      t[2].ra[i].cg_mp(t[2].bonus[roud][0] + 1);
    }
    bfgt(t[1]), bfgt(t[2]);            //buff增益
    if (kil == roud)
      over(t[3 - killt]);
    roud++;
}
```
### 攻击函数
一个计算伤害，一个扣除血量，能更方便计算普攻的伤害。
```cpp
int atkdg(Race &defer, int batt, int ratt) // 计算伤害
{
	int D = Max(defer.f_def + defer.s_def, 0);
	if (defer.talent == 1) return -(Max(batt - D, 0) + ratt - ratt / 2);//天赋：血肉皮囊
	else return -(Max(batt - D, 0) + ratt);
}
```
```cpp
void attack(Team &def, Race &defer, int batt, int ratt) // 扣除血量
{
	defer.cg_mp(1);
	defer.cg_hp(atkdg(defer, batt, ratt));
	def.num -= defer.did();
	if (!def.num) over(t[3 - def.id]);
	return;
}
```
### 处理攻击者
我们可以一起处理技能、普攻、每个人的优先攻击目标。
```cpp
struct Satk // 发动技能的人
{
	int skill, id;//技能编号，使用者编号
} sr;
struct Patk // 发动普攻的人
{
	int p, id, atkhp, hp;//被攻击目标，攻击者编号，伤害，被攻击者的血量
} pr;
void pfgt(Team &atk, Team &def) // 确定技能与普攻的人
{
	pr.hp = -1, pr.atkhp = 10;    // 普攻使用者
	sr.skill = -1;                // 技能使用者
	L(i, 1, n)
	{
		Race atker = atk.ra[i];
		if (atker.die) continue;
		int k = choose(def, atk.ra[i]);  // 确定每个人的优先目标
		atk.ra[i].p = k;
		int dhp = def.ra[k].hp, ahp;
		if (dhp >= pr.hp)
		{
			int A = atker.f_atk + atker.s_atk;  // 计算普攻伤害

			if (atker.talent == 4) ahp = atkdg(def.ra[k], 0, A);//天赋：超凡入圣
			else ahp = atkdg(def.ra[k], A, 0);
			if (atker.talent == 2) ahp += atkdg(def.ra[k], 0, atker.t_x);//天赋：星河力量投射

			if (dhp > pr.hp) pr.atkhp = ahp, pr.p = k, pr.id = i, pr.hp = dhp;
			else if (ahp <= pr.atkhp) pr.atkhp = ahp, pr.p = k, pr.id = i, pr.hp = dhp;
		}

		if (atker.skill >= sr.skill && atker.mp == atker.max_mp)
			sr.skill = atker.skill, sr.id = i;
	}
	return;
}
```
### 技能效果
这一部分可以说是整道题中最重要的部分之一。  
要注意 buff 的增益，攻击力和防御力的 buff 可以在触发时就加上，等到增益结束再减去。如果 buff 的持续时间超过最大回合，就不用继续添加了  
10 号技能翻倍的时**基础攻击力**和**基础防御力**千万不要写错了。
```cpp
void sfgt(Team &atk, Team &def) // 技能
{
	int idp = sr.id;
	Race atker = atk.ra[idp];
	assert(atker.mp == atker.max_mp);
	int A = Max(atker.f_atk + atker.s_atk, 1);
	atk.ra[idp].mp = 0;
	int x = atker.s_x, y = atker.s_y, z = atker.s_z;

	if (atker.skill == 1) // 格林炸裂！
	{
		L(i, 1, n)
		if (!def.ra[i].die)
			attack(def, def.ra[i], x, 0), def.ra[i].cg_mp(-def.ra[i].mp / 10);
	}
	if (atker.skill == 2) // 日昇之雨！
	{
		L(i, 1, n)
		if (!def.ra[i].die)
			attack(def, def.ra[i], 0, A);
	}
	if (atker.skill == 3) // 天楼霸断剑！
	{
		L(i, 1, n)
		if (!def.ra[i].die)
			attack(def, def.ra[i], Min(def.ra[i].max_hp / 10, x * A), 0);
	}
	if (atker.skill == 4) // 演出开始！
		L(i, roud, Min(roud + x - 1, Round))
			atk.bonus[i][0] += y;
	if (atker.skill == 5) // 天狼噬斩！
	{
		int pr = atker.p;
		def.ra[pr].s_def -= x;
		attack(def, def.ra[pr], 0, A);
	}
	if (atker.skill == 6) // 地(太)球(虚)蓝(苍)色(蓝)闪(闪)电！
	{
		int pr = atker.p;
		attack(def, def.ra[pr], 0, A);
		L(i, 1, n)
		def.ra[i].s_atk -= y;
		def.bonus[Min(roud + x - 1, Round)][1] += y;
	}
	if (atker.skill == 7) // 极光绽放！
	{
		int Min_hp = 1e9 + 10, mi;
		L(i, 1, n)
		{
			if (!atk.ra[i].die && Min_hp > atk.ra[i].hp)
				Min_hp = atk.ra[i].hp, mi = i;
			atk.ra[i].s_atk += y;
		}
		atk.ra[mi].cg_hp(z);
		atk.bonus[Min(roud + x - 1, Round)][1] -= y;
	}
	if (atker.skill == 8) // 流星！
	{
		L(i, 1, n)
		{
			attack(def, def.ra[i], A, 0);
			def.ra[i].s_def -= y;
		}
		def.bonus[Min(roud + x - 1, Round)][2] += y;
	}
	if (atker.skill == 9) // 精灵庇护！
	{
		L(i, 1, n)
		atk.ra[i].cg_hp(z), atk.ra[i].s_def += y;
		atk.bonus[Min(roud + x - 1, Round)][2] -= y;
	}
	if (atker.skill == 10) // 全力超全开！轮回之终末！
	{
		L(i, 1, n)
		{
			if (atk.ra[i].skill == 10) atk.ra[i].skill = 0;
			if (def.ra[i].skill == 10) def.ra[i].skill = 0;
			atk.ra[i].f_atk *= 2, atk.ra[i].f_def *= 2;
			atk.ra[i].hp = Max(atk.ra[i].hp, atk.ra[i].max_hp / 2);
			atk.ra[i].mp = Max(atk.ra[i].mp, atk.ra[i].max_mp / 2);
		}
		L(i, roud, Min(roud + x - 1, Round))
			atk.bonus[i][0]++;
		kil = roud + x - 1, killt = atk.id;
	}
	atk.ra[idp].cg_mp(1);
	if (atker.talent == 5)//天赋：科技至上
		atk.ra[idp].cg_mp(atker.t_y);
	return;
}
```
### 普通攻击
这部分不难实现，要注意血量的扣除，不要写错。
```cpp
void ofgt(Team &atk, Team &def){ // 普攻
	int p = pr.p;
	def.ra[p].cg_mp(1);
	def.ra[p].cg_hp(pr.atkhp);
	def.num -= def.ra[p].did();
	if (!def.num) over(atk);
	if (atk.ra[pr.id].talent == 5)//天赋：科技至上
		atk.ra[pr.id].cg_hp(atk.ra[pr.id].t_x);
	atk.ra[pr.id].cg_mp(1);
}
```
### 处理buff增益
在每一个回合结束处理就好了。
```cpp
}
void bfgt(Team &T) { // buff计算
	L(i, 1, n)
	{
		T.ra[i].s_atk += T.bonus[roud][1];
		T.ra[i].s_def += T.bonus[roud][2];
	}
}
```
### 结束与死亡判断
```cpp
void over(Team &win) // 结束
{
	printf("%d\n", roud);
	if (win.id == 1) puts("Alice");
	else puts("Bob");
	L(i, 1, n)
	if (win.ra[i].die) printf("0 ");
	else printf("%d ", win.ra[i].hp);
	putchar('\n');
	exit(0);
}
```
如果已经有一方输了，会直接结束！！！
```cpp
int did() // 死亡判断
	{
		if (!die && hp <= 0)
		{
			hp = 0, die = 1;
			return 1;
		}
		return 0;
	}
```

## 后记
我自己掉的坑:
- buff 的效果看错了，加攻击力写成加防御力。
- $mp$ 和 $hp$ 写错。
  
其他要注意的点：
- 选择攻击者的**判断顺序**。
- 选择**技能攻击者**是一定要**初始设为** $-1$ 不然 $0$ 号技能就可能不能使用了。
- $A = \max(\text{atk} + \Delta{\text{atk}}, 1)$，$D = \max(\text{def} + \Delta{\text{def}}, 0)$，不要把中间的 $1$ 和 $0$ 写错。
- 调用**函数**时，如果有**结构体的参数**，要用引用的方式，不然容易 TLE。

## 完整代码
我的 $300$ 行超长代码就放在云剪贴板了。  
[提交记录](https://www.luogu.com.cn/record/175908886)   
[代码](https://www.luogu.com.cn/paste/ijxuzhz9)  
如果有人不理解代码中的函数、变量的意思，可以私信[我](https://www.luogu.com.cn/user/755820)。
