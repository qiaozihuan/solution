# 题解 - 那些脑海里最珍贵的

[**佬夫的博客(空间跳跃)**](https://www.luogu.com.cn/blog/Glory-of-the-King/solution-p9381)

## Description

故事的世界观大概是这样的。这个世界的人分为三类，根据其某种特点被直接命名为 Weak，Average 和 Strong。你可以理解为这是一个关于种族或者职业的分类。

两个队伍之间发生了一场回合制战斗。你知道双方做了什么，现在希望你把所有的细节还原出来。

一道[多种族团队对战类回合制**纯模拟**游戏](https://www.luogu.com.cn/problem/P9381)。

## Import
- **写大模拟时**

	**1.** ~~像我们这种蒟蒻~~读题至少 $5$ 遍。~~我不信你不看题也能写。~~

	**2.** 先对所有信息做一个简单的**统计**，可以拿笔记下来，让你的思路更清晰。

	**3.** 输入部分打完后~~强烈~~建议将样例输入后**输出一遍**检查一下。

	**4.** 对每一个觉得有必要记录的信息（变量意义，函数作用等等）**注释**在代码后方，防止敲完后面的代码回头再看时忘记。

	**5.** **不要**全写在主函数里，可以将步骤拆分成多个函数，这样会使代码层次更清晰，检查时也会更方便。

	**6.** 信息量大的话，可以先拿**部分分**。

	**7.** **不要**压行，保持代码**优雅、明确**。
	
   **8.** 个人建议先自己写一会儿，实在不晓得错哪了再开题解~~瞻仰~~他人代码。
- **本题我认为比较重要的点**

	**1.** 「Weak 种族」的「被动技能」仅在本队「回合」开始时发动，「Average 种族」和「Strong 种族」的「被动技能」是一直开着的，除非他们「倒下」了。

	**2.** $1$ 到 $5$ 级的「技能」效果由斜杠隔开，这里指的「等级」是「技能等级」，而不是队员的「等级」更不是该队拥有该技能的人数。~~我一开始理解错了。~~

	**3.** 「Average 种族」的「主动技能」仅在使用该「主动技能」这一队的「回合」结束时触发，敌人的「回合」结束时并不会触发。

	**4.** 「Average 种族」和「Strong 种族」的「被动技能」是叠加的，而不是相乘的，即增加的不是原先加成的百分比。

	**5.** 每个「回合」开始前先处理「Weak 种族」的「被动技能」，每个「回合」的最后再处理「Average 种族」的「主动技能」。

	**6.** 建议将「伤害」计算单独分出写一个函数，每次「伤害」计算后在那个函数内 **check** 一下是否有队员「倒下」，这样要是写错了只要改一个地方就行了。

	**7.** 计算完本次「攻击」的**所有**「伤害」之后再把「技能加成」赋值为 $1$。**注：**「技能」效果不算「攻击」。

	**8.** 一个人「倒下」之后每个「回合」就不会再受到「Average 种族」的「主动技能」所造成的「体力值」减少，更不用输出。

	**9.** 交战双方的队员是**一字排开**的，而不是一个环。~~我把他当成环做了。~~

	**10.** 「主动技能」的施加对象可能是队友也可能是敌人。

	**11.** 对每个队伍更新「行动」的人应当在该队伍的「回合」开始时，而不能在结束时，因为在敌人的「回合」可能会将「行动」的队友击倒。

	**12.** 要及时处理好体力值的下限和上限，即始终满足 $0 \le hp \le maxhp$。

	**13.** 对于「被动技能」的上限，可以先计算出总数值，使用「技能」时再处理上限。

	**14.** 「武器」「G」乘的是 $x\%$，而不是 $x$。

- **主要信息**

	「种族」、「体力值」、「体力上限」、「主动技能等级」、「被动技能等级」、「防御加成」、「攻击加成」、「基础攻击指数」、「基础防御指数」、「武器类型」、「武器攻击力」、「技能加成」、西侧的队员、东侧的队员、接下来「行动」的人、队员总数、剩余队员人数。

（队员的「等级」其实没什么用，可以当个摆设，彰显这个队员可能会比较厉害？）

- WA 了好几遍也不要放弃，再多读几遍题目，或许错误就被你找出来了。

其实这道大模拟实现起来比[猪国杀](https://www.luogu.com.cn/problem/P2482)简单一点，只是有关数字的信息比较多，还大多都是小数，不怎么好处理，比较好的解决方法就是先把那些会用到的小数存数组里。（码量还是蛮大的，和猪国杀差不多）

基本上大样例过了就能 **AC**。~~这是我见过**最良心**的一个大样例，没有之一。~~


## Code

```cpp
#include <iostream>
using namespace std;
const double weak[6] = {0, 0.1, 0.12, 0.15, 0.17, 0.2}; //weak的主动技能
const double ave[6] = {0, 0.06, 0.07, 0.08, 0.09, 0.1}; //average的主动技能
const double strong[6] = {1, 2.1, 2.17, 2.24, 2.32, 2.4}; //strong的主动技能
const double W[6] = {0, 0.013, 0.016, 0.019, 0.022, 0.025}; //weak的被动技能
const double AS[6] = {0, 0.01, 0.02, 0.03, 0.04, 0.05}; //Average\Strong被动技能
const double pos[6] = {1.25, 1, 0.75, 0, 0.75, 1}; //方位加成
const char steam[2][6] = {"North","South"};
int t;
struct team{
	int num[8], left[8], right[8], lv[8], hp[8], maxhp[8], skill[8], P[8], total, res, id, DB[8], DBdamage[8];
	//种族编号,西侧队员,东侧队友,队员等级,体力,体力上限,主动等级,被动等级,队员数,剩余队员数,行动的人,average的主动技能剩余回合数及伤害
	double atk[8], def[8], weapon_atk[8], Sadd[8], WP, AP, SP;
	//基础攻击指数,基础防御指数,武器攻击力,技能加成,weak被动技能效果,average被动技能效果,strong被动技能效果
	char weapon[8], type[8][8]; //武器类型,种族
} s[2];
int read(){
	int x = 0;
	char a = getchar();
	while(a < '0' || '9' < a) a = getchar();
	while('0' <= a && a <= '9') x = (x << 3) + (x << 1) + (a ^ 48), a = getchar();
	return x;
}
void insert(int left[], int right[], int p, int &x){ //插入
	left[x] = p, right[x] = right[p];
	left[right[p]] = x, right[p] = x;
}
void build(team &x){
	x.left[0] = x.right[0] = x.SP = x.AP = 1;
	for(int i = 2; i <= x.res; ++ i) //手搓链表
		insert(x.left, x.right, (i == 4 || i == 6? i - 2: i == 2? 1: 0), i);
	for(int i = 1; i <= x.res; ++ i){ //读入队伍信息,比较臃肿
		scanf("%s", x.type[i]);
		x.lv[i] = read();
		x.maxhp[i] = x.hp[i] = read();
		scanf("atk=%lf", &x.atk[i]);
		scanf(" def=%lf", &x.def[i]);
		x.skill[i] = read();
		x.P[i] = read();
		x.weapon[i] = getchar();
		scanf(" weaponatk=%lf", &x.weapon_atk[i]);
		x.Sadd[i] = 1;
		if(x.type[i][0] == 'W') x.num[i] = 1, x.WP += W[x.P[i]];
		else if(x.type[i][0] == 'A') x.num[i] = 2, x.AP += AS[x.P[i]];
		else x.num[i] = 3, x.SP += AS[x.P[i]];;
	}
}
void check(team &x, int &target){ //检查是否倒下并料理后世
	if(x.hp[target] <= 0){
		x.hp[target] = 0;
		x.left[x.right[target]] = x.left[target];
		x.right[x.left[target]] = x.right[target];
		-- x.res;
		if(x.type[target][0] == 'W') x.WP -= W[x.P[target]];
		else if(x.type[target][0] == 'A') x.AP -= AS[x.P[target]];
		else x.SP -= AS[x.P[target]];
	}
}
void Damage(int &from, bool &turn, int &target, bool &other, double damage, int atkpos, int ddgpos){ //damage基础攻击强度
	double x = damage * s[turn].Sadd[from] * (s[turn].SP > 1.1? 1.1: s[turn].SP) * pos[(atkpos - ddgpos + 6) % 6]; //攻击强度
	if((s[turn].num[from] - s[other].num[target] + 3) % 3 == 1) x *= 1.1; //种族克制加成是有规律的
	else if((s[turn].num[from] - s[other].num[target] + 3) % 3 == 2) x *= 0.9;
	int reduce = x / (s[other].def[target] * (s[other].AP > 1.1? 1.1: s[other].AP));
	s[other].hp[target] -= reduce;
	check(s[other], target);
	printf("%s %d took %d damage from %s %d -> %d/%d\n", steam[other], target, reduce, steam[turn], s[turn].id, s[other].hp[target], s[other].maxhp[target]);
}
void Average(team &x, bool turn){
	for(int i = 1; i <= x.total; ++ i)
		if(x.hp[i] > 0 && x.DB[i] > 0){
			x.hp[i] -= x.DBdamage[i];
			x.DB[i] --;
			check(x, i);
			printf("%s %d took %d damage from skill -> %d/%d\n", steam[turn], i, x.DBdamage[i], x.hp[i], x.maxhp[i]);
		}
}
void Weak(team &x, bool &turn, int &p, int restore){ //weak技能
	if(0 < x.hp[p] && x.hp[p] < x.maxhp[p]){
		x.hp[p] += restore;
		if(x.hp[p] > x.maxhp[p]) x.hp[p] = x.maxhp[p];
		printf("%s %d recovered +%d hp -> %d/%d\n", steam[turn], p, restore, x.hp[p], x.maxhp[p]);
	}
}
void Weak_p(team &x, bool &turn){ //weak被动技能
	if(x.WP > 0)
		for(int i = 1; i <= x.total; ++ i)
			Weak(x, turn, i, x.maxhp[i] * (x.WP > 0.05? 0.05: x.WP));
}
int nex(team &x){ //change行动的人
	for(int i = x.id + 1; i <= x.total; ++ i)
		if(x.hp[i] > 0) return x.id = i;
	for(int i = 1; i < x.id; ++ i)
		if(x.hp[i] > 0) return x.id = i;
	return x.id;
}
void output(){ //输出两个队伍的成员状态
	printf("North:");
	for(int i : {5, 3, 1, 2, 4, 6})
		if(i <= s[0].total) printf(" %d/%d", s[0].hp[i], s[0].maxhp[i]);
	puts("");
	printf("South:");
	for(int i : {5, 3, 1, 2, 4, 6})
		if(i <= s[1].total) printf(" %d/%d", s[1].hp[i], s[1].maxhp[i]);
	puts(""), puts("");
}
int main(){
	s[1].res = s[1].total = read(), s[0].res = s[0].total = read();
	build(s[1]), build(s[0]);
	t = read();
	for(int i = 1; i <= t; ++ i){
		char a = getchar();
		while(a < 'a' || 'z' < a) a = getchar();
		bool turn = i & 1, other = !turn;
		int from = nex(s[turn]), target = read(); //行动的人,目标
		Weak_p(s[turn], turn);
		if(a == 'a'){ //普通攻击
			int atkpos = read(), ddgpos = read(); //攻击方位,闪躲方位
			Damage(from, turn, target, other, s[turn].atk[from] * s[turn].weapon_atk[from], atkpos, ddgpos);
			s[turn].Sadd[from] = 1;
		}
		else if(a == 'p'){ //特殊攻击
			int atkpos = read(), ddgpos = read();
			if(s[turn].weapon[from] == 'B') Damage(from, turn, target, other, s[turn].atk[from] * s[turn].weapon_atk[from] * 1.25, atkpos, ddgpos);
			else if(s[turn].weapon[from] == 'G'){
				int lft = s[other].left[target], rt = s[other].right[target], cnt = 1 + (lft > 0) + (rt > 0);
				Damage(from, turn, target, other, s[turn].atk[from] * s[turn].weapon_atk[from] * 1.35 / cnt, atkpos, ddgpos);
				if(lft) Damage(from, turn, lft, other, s[turn].atk[from] * s[turn].weapon_atk[from] * 1.35 / cnt, atkpos, ddgpos);
				if(rt) Damage(from, turn, rt, other, s[turn].atk[from] * s[turn].weapon_atk[from] * 1.35 / cnt, atkpos, ddgpos);
			}
			else{
				int lft = s[other].left[target], rt = s[other].right[target];
				Damage(from, turn, target, other, s[turn].atk[from] * s[turn].weapon_atk[from] * 1.15, atkpos, ddgpos);
				if(lft) Damage(from, turn, lft, other, s[turn].atk[from] * s[turn].weapon_atk[from] * 0.23, atkpos, ddgpos);
				if(rt) Damage(from, turn, rt, other, s[turn].atk[from] * s[turn].weapon_atk[from] * 0.23, atkpos, ddgpos);
			}
			s[turn].Sadd[from] = 1;
		}
		else{ //主动技能
			printf("%s %d applied %s skill to %s %d\n", steam[turn], from, s[turn].type[from], steam[s[turn].type[from][0] == 'A'? other: turn], target);
			if(s[turn].type[from][0] == 'W') Weak(s[turn], turn, target, s[turn].maxhp[target] * weak[s[turn].skill[from]]);
			else if(s[turn].type[from][0] == 'A') s[other].DB[target] = 3, s[other].DBdamage[target] = s[other].maxhp[target] * ave[s[turn].skill[from]];
			else s[turn].Sadd[target] = strong[s[turn].skill[from]];
		}
		Average(s[other], other);
		output();
	}
	if(s[1].res == 0) puts("Team North won.");
	else if(s[0].res == 0) puts("Team South won.");
	return 0;
}
```
$\texttt{2023 年 8 月 16 日 update:}$ 删了很多废话。
