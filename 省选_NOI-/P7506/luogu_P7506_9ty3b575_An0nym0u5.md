# [题目传送门](https://www.luogu.com.cn/problem/P7506)

本蒟蒻的第一篇题解，不喜轻喷>_<。

~~这道题与猪国杀相比算是纯良的了。~~

一道大模拟题目。

# 1. 读题：

## 1. 游戏说明：

1. 一局游戏分为多轮游戏，一轮游戏分为多个回合；
2. 一轮游戏从上一轮的失败者开始；
3. 上一轮游戏**除了手牌**，其他（状态）都会[清零](https://www.luogu.com.cn/record/295298443)；
4. 每一回合每名玩家都必须打出恰好一张牌；
5. 当无论如何打出的牌都会使 $p$ 大于 $99$，游戏失败。

## 2. 牌型介绍：

|类型  |标识        |效果        |
|:--:|:--------:|:--------:|
|$A$ |$A$ + $x$（$x$ 为数字，下同）|使 $p$ + $x$|
|$B$ |$B$ + $x$ |使 $p-x$|
|$C$ |$C$ + $x$ |使 $p*x$|
|$D$ |$D$ + $x$ |使 $p/x$|
|$E$ |$E$ + $x$ |使 $p=x$|
|解牌|$\tt {PASS\ TURN\ DOUBLE}$     |特殊效果      |

### 解牌：

- `PASS`：跳过当前回合，无实际效果；
- `TURN`：反转出牌顺序；
- `DOUBLE`：使下一个人附加 $\tt{DOUBLE}$ 效果。

#### DOUBLE 效果：
> 要出两张牌（先打一摸一，再打一摸一，需要保持全程总数不超过 $99$ 才能保证不失败）。

> **附加说明**：如果你被施加了 $\tt{DOUBLE}$ 的效果，但是你第一张出了解牌（三种解牌都可以），那么你就会立即解除 $\tt{DOUBLE}$ 效果，跳过这一回合，**并且将效果转移到下一名玩家。** $\tt{DOUBLE}$ 效果不能叠加。

$\tt {DOUBLE}$ 效果就是要出两张牌，但是如果第一张出的是**解牌**（或许可以理解为技能牌），就不用出第二张牌，还可以把 $\tt {DOUBLE}$ 效果传递给下一个人。

## 3. 游戏流程：
题目里是写死了每位玩家的选牌策略：

### 有 $\tt {DOUBLE}$ 状态：

优先选择解牌（按$\tt {PASS\ TURN\ DOUBLE}$ 的顺序考虑）。

如果没有解牌，就按照 除 -> 减 -> 加 -> 乘 -> 固定牌 的顺序选取能使 $p$ **最小**的牌。

出完第一张牌后，按照无 $\tt {DOUBLE}$ 状态出牌。

### 无 $\tt {DOUBLE}$ 状态：

按照 乘 -> 加 -> 减 -> 除 -> 固定牌 的顺序选取能使 $p$ **最大**的牌。

其次考虑解牌（按$\tt {PASS\ TURN\ DOUBLE}$ 的顺序考虑）。

如果出什么牌都会让 $p$ 大于 $99$ 则当轮游戏结束，丢弃所有手牌，重新从牌堆里摸三张牌。

# 2. 做题：

## 1.思路：

游戏类的模拟我们考虑定义一个结构体`player`来存储每位玩家，包含玩家信息和行动。

```cpp line-numbers
struct player{
	string name;
	int pre,nxt,id;        //当前玩家的上家和下家，当前玩家的编号
	vector<int> a;         //加法牌
	vector<int> b;         //减法牌
	vector<int> c;         //乘法牌
	vector<int> d;         //除法牌
	vector<int> e;         //固定牌
	vector<string> jie;    //解牌
	bool db=false;         //DOUBLE效果
}
```

### 行动一：初始化

我们把上面提到的基本信息初始化好。

```cpp line-numbers
	void init(int d) {                                     //初始化
		id=d;
		pre=(id==1?n:id-1);
		nxt=(id==n?1:id+1);
		
		string temp;
		cin>>temp;
		name=temp;
		
		for(int i=1;i<=3;i++) {
			cin>>temp;
			add(temp);
		}
	}
```

### 行动二：摸牌

```cpp line-numbers
	void add(string card) {         //摸牌
		if(card[0]=='A') {
			if(card.size()==2) a.push_back(card[1]-'0');
			else a.push_back((card[1]-'0')*10+card[2]-'0');
		}
		else if(card[0]=='B') {
			if(card.size()==2) b.push_back(card[1]-'0');
			else b.push_back((card[1]-'0')*10+card[2]-'0');
		}
		else if(card[0]=='C') {
			c.push_back(card[1]-'0');
		}
		else if(card[0]=='D'&&card!="DOUBLE") {           //注意'D'开头的还有可能是DOUBLE
			d.push_back(card[1]-'0');
		}
		else if(card[0]=='E') {
			if(card.size()==2) e.push_back(card[1]-'0');
			else e.push_back((card[1]-'0')*10+card[2]-'0');
		}
		else {
			jie.push_back(card);
		}
	}
```

### 行动三：出牌

首先我们特判一下当前玩家有没有 $\tt{DOUBLE}$ 效果，如果有，就按照 $\tt{DOUBLE}$ 效果出一次牌，再调用一遍普通出牌行动就好了。

我们定义`pos`为选中牌的下标，`choose`为选中牌的类型。

**注意：一定要按照题目给的牌型考虑顺序模拟。**

:::info[代码]
```cpp line-numbers
	void chu_card() {                                                      //出牌
		if(db) {                                                           //选解牌
			int pos=-1;
			for(int i=0;i<jie.size();i++) {
				if(jie[i]=="PASS") {                                           //先选择 PASS
					pos=i;
				}
				else if(pos==-1||(jie[pos]!="PASS"&&jie[i]=="TURN")) {         //其次选 TURN
					pos=i;
				}
				else if(pos==-1&&jie[i]=="DOUBLE") {                           //最后选 DOUBLE
					pos=i;
				}
			}
			if(pos!=-1) {
				cout<<name<<" used "<<jie[pos]<<",now p="<<p<<".\n";            //输出
				if(jie[pos]=="PASS") {
					db=false;                                                     //解除 DOUBLE 效果
					jie.erase(jie.begin()+pos);
					
					add(cards.back());
					cards.pop_back();
					
					if(re_turn) {                                           //把 DOUBLE 效果传递给下一个人
						add_double(pre);
					}
					else {
						add_double(nxt);
					}
					return;
				}
				else if(jie[pos]=="TURN") {
					re_turn=!re_turn;                                        //修改出牌顺序
					db=false;
					jie.erase(jie.begin()+pos);
					
					add(cards.back());
					cards.pop_back();
					
					if(re_turn) {
						add_double(pre);
					}
					else {
						add_double(nxt);
					}
					return;
				}
				else {
					if(re_turn) {
						add_double(pre);
						db=false;
						jie.erase(jie.begin()+pos);
						
						add(cards.back());
						cards.pop_back();
						return;
					}
					else {
						add_double(nxt);
						db=false;
						jie.erase(jie.begin()+pos);
						
						add(cards.back());
						cards.pop_back();
						return;
					}
				}
			}
			int min_p=p;                                             //存储最小的 p 值
			char choose;
			for(int i=0;i<d.size();i++) {                            //按照 除 -> 减 -> 加 -> 乘 -> 固定 的顺序
				int res=(p%2==0?p/d[i]:(p>=0?p/d[i]:p/d[i]-1));
				if((pos==-1&&res<=99)||(res<min_p&&res<=99)) {         //如果还没有选中牌，就先随便选一张合规的
					min_p=res;
					pos=i;
					choose='d';
				}
			}
			for(int i=0;i<b.size();i++) {
				if((pos==-1&&p-b[i]<=99)||(p-b[i]<min_p&&p-b[i]<=99)) {
					min_p=p-b[i];
					pos=i;
					choose='b';
				}
			}
			for(int i=0;i<a.size();i++) {
				if((pos==-1&&p+a[i]<=99)||(p+a[i]<min_p&&p+a[i]<=99)) {
					min_p=p+a[i];
					pos=i;
					choose='a';
				}
			}
			for(int i=0;i<c.size();i++) {
				if((pos==-1&&p*c[i]<=99)||(p*c[i]<min_p&&p*c[i]<=99)) {
					min_p=p*c[i];
					pos=i;
					choose='c';
				}
			}
			for(int i=0;i<e.size();i++) {
				if((pos==-1&&e[i]<=99)||(e[i]<min_p&&e[i]<=99)) {
					min_p=e[i];
					pos=i;
					choose='e';
				}
			}
			if(pos!=-1) {                                                        //选中了牌
				if(choose=='c') {
					p=min_p;
					cout<<name<<" used "<<'C'<<c[pos]<<",now p="<<p<<".\n";          //输出
					c.erase(c.begin()+pos);
				}
				else if(choose=='a') {
					p=min_p;
					cout<<name<<" used "<<'A'<<a[pos]<<",now p="<<p<<".\n";
					a.erase(a.begin()+pos);
				}
				else if(choose=='b') {
					p=min_p;
					cout<<name<<" used "<<'B'<<b[pos]<<",now p="<<p<<".\n";
					b.erase(b.begin()+pos);
				}
				else if(choose=='d') {
					p=min_p;
					cout<<name<<" used "<<'D'<<d[pos]<<",now p="<<p<<".\n";
					d.erase(d.begin()+pos);
				}
				else if(choose=='e') {
					p=min_p;
					cout<<name<<" used "<<'E'<<e[pos]<<",now p="<<p<<".\n";
					e.erase(e.begin()+pos);
				}
				add(cards.back());
				cards.pop_back();
				db=false;
				chu_card();                                        //再递归执行一遍出牌
				return;                                            //因为 DOUBLE 效果要出两张牌，
			}                                                      //第二张牌的出牌策略和正常的出牌策略是一样的。
			else {                                                           //没选中牌，游戏失败
				cout<<name<<" lost the game.\n";
				a.clear();
				b.clear();
				c.clear();
				d.clear();
				e.clear();
				jie.clear();
				
				loser=id;
				game_over=true;
				
				add(cards.back());
				cards.pop_back();
				add(cards.back());
				cards.pop_back();
				add(cards.back());
				cards.pop_back();
				
				return;
			}
		}
```
:::

看着代码量很多，其实并不难写，写好一类然后复制就行了。

这里有一个很坑的点，C++除法是**向零取整**的，也就是说负数除以整数会多一，需要特判一下，否则你就会得到[万紫千红](https://www.luogu.com.cn/record/295147261)。

然后是没有 $\tt{DOUBLE}$ 效果的出牌，**牌型考虑顺序和有 $\tt{DOUBLE}$ 效果的顺序不一样！！！**

:::info[代码]
```cpp line-numbers
		if(!db) {
			int max_p=p,pos=-1;
			char choose;
			for(int i=0;i<c.size();i++) {                     //按照 乘 -> 加 -> 减 -> 除 -> 固定 的顺序
				if((pos==-1&&p*c[i]<=99)||(p*c[i]>max_p&&p*c[i]<=99)) {
					max_p=p*c[i];
					pos=i;
					choose='c';
				}
			}
			for(int i=0;i<a.size();i++) {
				if((pos==-1&&p+a[i]<=99)||(p+a[i]>max_p&&p+a[i]<=99)) {
					max_p=p+a[i];
					pos=i;
					choose='a';
				}
			}
			for(int i=0;i<b.size();i++) {
				if((pos==-1&&p-b[i]<=99)||(p-b[i]>max_p&&p-b[i]<=99)) {
					max_p=p-b[i];
					pos=i;
					choose='b';
				}
			}
			for(int i=0;i<d.size();i++) {
				int res=(p%2==0?p/d[i]:(p>=0?p/d[i]:p/d[i]-1));
				if((pos==-1&&res<=99)||(res>max_p&&res<=99)) {
					max_p=res;
					pos=i;
					choose='d';
				}
			}
			for(int i=0;i<e.size();i++) {
				if((pos==-1&&e[i]<=99)||(e[i]>max_p&&e[i]<=99)) {
					max_p=e[i];
					pos=i;
					choose='e';
				}
			}
			if(pos!=-1) {                                                     //选中了牌
				if(choose=='c') {
					p=max_p;
					cout<<name<<" used "<<'C'<<c[pos]<<",now p="<<p<<".\n";
					c.erase(c.begin()+pos);
				}
				else if(choose=='a') {
					p=max_p;
					cout<<name<<" used "<<'A'<<a[pos]<<",now p="<<p<<".\n";
					a.erase(a.begin()+pos);
				}
				else if(choose=='b') {
					p=max_p;
					cout<<name<<" used "<<'B'<<b[pos]<<",now p="<<p<<".\n";
					b.erase(b.begin()+pos);
				}
				else if(choose=='d') {
					p=max_p;
					cout<<name<<" used "<<'D'<<d[pos]<<",now p="<<p<<".\n";
					d.erase(d.begin()+pos);
				}
				else if(choose=='e') {
					p=max_p;
					cout<<name<<" used "<<'E'<<e[pos]<<",now p="<<p<<".\n";
					e.erase(e.begin()+pos);
				}
				add(cards.back());
				cards.pop_back();
				return;
			}
			else {                                                        //没选中牌，考虑解牌
				for(int i=0;i<jie.size();i++) {
					if(jie[i]=="PASS") {
						pos=i;
					}
					else if(pos==-1||(jie[pos]!="PASS"&&jie[i]=="TURN")) {
						pos=i;
					}
					else if(pos==-1&&jie[i]=="DOUBLE") {
						pos=i;
					}
				}
				if(pos==-1) {                                             //无牌可出，游戏失败
					cout<<name<<" lost the game.\n";
					a.clear();
					b.clear();
					c.clear();
					d.clear();
					e.clear();
					jie.clear();
					
					loser=id;
					game_over=true;
					
					add(cards.back());
					cards.pop_back();
					add(cards.back());
					cards.pop_back();
					add(cards.back());
					cards.pop_back();
					
					return;
				}
				else {
					cout<<name<<" used "<<jie[pos]<<",now p="<<p<<".\n";       //输出
					if(jie[pos]=="PASS") {
						jie.erase(jie.begin()+pos);
						
						add(cards.back());
						cards.pop_back();
						return;
					}
					else if(jie[pos]=="TURN") {
						re_turn=!re_turn;
						jie.erase(jie.begin()+pos);
						
						add(cards.back());
						cards.pop_back();
						return;
					}
					else {
						if(re_turn) {
							add_double(pre);
							jie.erase(jie.begin()+pos);
							
							add(cards.back());
							cards.pop_back();
							return;
						}
						else {
							add_double(nxt);                               //施加 DOUBLE 效果给下一个人
							jie.erase(jie.begin()+pos);
							
							add(cards.back());
							cards.pop_back();
							return;
						}
					}
				}
			}
		}
```
:::

---

玩家的基本行动已经写好了，接下来我们维护一些全局变量。

```cpp line-numbers
player players[33];                     //存储玩家的数组

void add_double(int id) {               //为编号为 id 的玩家施加 DOUBLE 效果
	players[id].db=true;
}

int loser=1;                            //上一轮游戏的失败者
int p;                                  //题目说明的 p 值
int n,m,k;                              //玩家数、游戏轮数、牌堆的牌数
bool re_turn=false;                     //出牌顺序是否反转
bool game_over=false;                   //本轮游戏是否结束
vector<string> cards;                   //牌堆
```

最后我们写一下主函数的逻辑：

```cpp line-numbers
int main() {
	cin>>n>>m>>k;
	for(int i=1;i<=n;i++) {
		players[i].init(i);
	}
	string temp;
	for(int i=1;i<=k;i++) {
		cin>>temp;
		cards.push_back(temp);
	}
	reverse(cards.begin(),cards.end());               //反转一下，以后抽牌用 back() 和 pop_back() 就好了
	for(int T=1;T<=m;T++) {
		cout<<"Round "<<T<<":\n";                     //注意输出的格式，尤其是冒号……
		int now=loser;
		while(!game_over) {                           //一直进行游戏到有一个人输了
			players[now].chu_card();
			if(re_turn) {
				now=players[now].pre;                 //如果出牌顺序反转了，那么下一个人就是上家
			}
			else {
				now=players[now].nxt;
			}
		}
		for(int i=1;i<=n;i++) {                       //清空 DOUBLE 状态
			players[i].db=false;
		}
		game_over=false;
		re_turn=false;
		p=0;                                          //p 一定一定要清零
	}
}
```

最后我们把以上内容整合一下就可以得到最后的AC代码啦！

:::info[完整代码]
```cpp line-numbers
#include<bits/stdc++.h>
using namespace std;

int loser=1;
int p;
int n,m,k;
bool re_turn=false;
bool game_over=false;
vector<string> cards;

void add_double(int id);

struct player {
	string name;
	int pre,nxt,id;
	vector<int> a;//加法牌
	vector<int> b;//减法牌
	vector<int> c;//乘法牌
	vector<int> d;//除法牌
	vector<int> e;//固定牌
	vector<string> jie;//解牌
	bool db=false;//DOUBLE效果
	
	void init(int d) {//初始化
		id=d;
		pre=(id==1?n:id-1);
		nxt=(id==n?1:id+1);
		
		string temp;
		cin>>temp;
		name=temp;
		
		for(int i=1;i<=3;i++) {
			cin>>temp;
			add(temp);
		}
	}
	
	void add(string card) {//摸牌
		if(card[0]=='A') {
			if(card.size()==2) a.push_back(card[1]-'0');
			else a.push_back((card[1]-'0')*10+card[2]-'0');
		}
		else if(card[0]=='B') {
			if(card.size()==2) b.push_back(card[1]-'0');
			else b.push_back((card[1]-'0')*10+card[2]-'0');
		}
		else if(card[0]=='C') {
			c.push_back(card[1]-'0');
		}
		else if(card[0]=='D'&&card!="DOUBLE") {
			d.push_back(card[1]-'0');
		}
		else if(card[0]=='E') {
			if(card.size()==2) e.push_back(card[1]-'0');
			else e.push_back((card[1]-'0')*10+card[2]-'0');
		}
		else {
			jie.push_back(card);
		}
	}
	
	void chu_card() {//出牌 乘->加->减->除->固定->解
		if(db) {//选解牌
			int pos=-1;
			for(int i=0;i<jie.size();i++) {
				if(jie[i]=="PASS") {
					pos=i;
				}
				else if(pos==-1||(jie[pos]!="PASS"&&jie[i]=="TURN")) {
					pos=i;
				}
				else if(pos==-1&&jie[i]=="DOUBLE") {
					pos=i;
				}
			}
			if(pos!=-1) {
				cout<<name<<" used "<<jie[pos]<<",now p="<<p<<".\n";
				if(jie[pos]=="PASS") {
					db=false;
					jie.erase(jie.begin()+pos);
					
					add(cards.back());
					cards.pop_back();
					
					if(re_turn) {
						add_double(pre);
					}
					else {
						add_double(nxt);
					}
					return;
				}
				else if(jie[pos]=="TURN") {
					re_turn=!re_turn;
					db=false;
					jie.erase(jie.begin()+pos);
					
					add(cards.back());
					cards.pop_back();
					
					if(re_turn) {
						add_double(pre);
					}
					else {
						add_double(nxt);
					}
					return;
				}
				else {
					if(re_turn) {
						add_double(pre);
						db=false;
						jie.erase(jie.begin()+pos);
						
						add(cards.back());
						cards.pop_back();
						return;
					}
					else {
						add_double(nxt);
						db=false;
						jie.erase(jie.begin()+pos);
						
						add(cards.back());
						cards.pop_back();
						return;
					}
				}
			}
			int min_p=p;
			char choose;
			for(int i=0;i<d.size();i++) {
				int res=(p%2==0?p/d[i]:(p>=0?p/d[i]:p/d[i]-1));
				if((pos==-1&&res<=99)||(res<min_p&&res<=99)) {
					min_p=res;
					pos=i;
					choose='d';
				}
			}
			for(int i=0;i<b.size();i++) {
				if((pos==-1&&p-b[i]<=99)||(p-b[i]<min_p&&p-b[i]<=99)) {
					min_p=p-b[i];
					pos=i;
					choose='b';
				}
			}
			for(int i=0;i<a.size();i++) {
				if((pos==-1&&p+a[i]<=99)||(p+a[i]<min_p&&p+a[i]<=99)) {
					min_p=p+a[i];
					pos=i;
					choose='a';
				}
			}
			for(int i=0;i<c.size();i++) {
				if((pos==-1&&p*c[i]<=99)||(p*c[i]<min_p&&p*c[i]<=99)) {
					min_p=p*c[i];
					pos=i;
					choose='c';
				}
			}
			for(int i=0;i<e.size();i++) {
				if((pos==-1&&e[i]<=99)||(e[i]<min_p&&e[i]<=99)) {
					min_p=e[i];
					pos=i;
					choose='e';
				}
			}
			if(pos!=-1) {//选中了牌
				if(choose=='c') {
					p=min_p;
					cout<<name<<" used "<<'C'<<c[pos]<<",now p="<<p<<".\n";
					c.erase(c.begin()+pos);
				}
				else if(choose=='a') {
					p=min_p;
					cout<<name<<" used "<<'A'<<a[pos]<<",now p="<<p<<".\n";
					a.erase(a.begin()+pos);
				}
				else if(choose=='b') {
					p=min_p;
					cout<<name<<" used "<<'B'<<b[pos]<<",now p="<<p<<".\n";
					b.erase(b.begin()+pos);
				}
				else if(choose=='d') {
					p=min_p;
					cout<<name<<" used "<<'D'<<d[pos]<<",now p="<<p<<".\n";
					d.erase(d.begin()+pos);
				}
				else if(choose=='e') {
					p=min_p;
					cout<<name<<" used "<<'E'<<e[pos]<<",now p="<<p<<".\n";
					e.erase(e.begin()+pos);
				}
				add(cards.back());
				cards.pop_back();
				db=false;
				chu_card();
				return;
			}
			else {//没选中牌 游戏失败
				cout<<name<<" lost the game.\n";
				a.clear();
				b.clear();
				c.clear();
				d.clear();
				e.clear();
				jie.clear();
				
				loser=id;
				game_over=true;
				
				add(cards.back());
				cards.pop_back();
				add(cards.back());
				cards.pop_back();
				add(cards.back());
				cards.pop_back();
				
				return;
			}
		}
		if(!db) {
			int max_p=p,pos=-1;
			char choose;
			for(int i=0;i<c.size();i++) {
				if((pos==-1&&p*c[i]<=99)||(p*c[i]>max_p&&p*c[i]<=99)) {
					max_p=p*c[i];
					pos=i;
					choose='c';
				}
			}
			for(int i=0;i<a.size();i++) {
				if((pos==-1&&p+a[i]<=99)||(p+a[i]>max_p&&p+a[i]<=99)) {
					max_p=p+a[i];
					pos=i;
					choose='a';
				}
			}
			for(int i=0;i<b.size();i++) {
				if((pos==-1&&p-b[i]<=99)||(p-b[i]>max_p&&p-b[i]<=99)) {
					max_p=p-b[i];
					pos=i;
					choose='b';
				}
			}
			for(int i=0;i<d.size();i++) {
				int res=(p%2==0?p/d[i]:(p>=0?p/d[i]:p/d[i]-1));
				if((pos==-1&&res<=99)||(res>max_p&&res<=99)) {
					max_p=res;
					pos=i;
					choose='d';
				}
			}
			for(int i=0;i<e.size();i++) {
				if((pos==-1&&e[i]<=99)||(e[i]>max_p&&e[i]<=99)) {
					max_p=e[i];
					pos=i;
					choose='e';
				}
			}
			if(pos!=-1) {//选中了牌
				if(choose=='c') {
					p=max_p;
					cout<<name<<" used "<<'C'<<c[pos]<<",now p="<<p<<".\n";
					c.erase(c.begin()+pos);
				}
				else if(choose=='a') {
					p=max_p;
					cout<<name<<" used "<<'A'<<a[pos]<<",now p="<<p<<".\n";
					a.erase(a.begin()+pos);
				}
				else if(choose=='b') {
					p=max_p;
					cout<<name<<" used "<<'B'<<b[pos]<<",now p="<<p<<".\n";
					b.erase(b.begin()+pos);
				}
				else if(choose=='d') {
					p=max_p;
					cout<<name<<" used "<<'D'<<d[pos]<<",now p="<<p<<".\n";
					d.erase(d.begin()+pos);
				}
				else if(choose=='e') {
					p=max_p;
					cout<<name<<" used "<<'E'<<e[pos]<<",now p="<<p<<".\n";
					e.erase(e.begin()+pos);
				}
				add(cards.back());
				cards.pop_back();
				return;
			}
			else {//没选中牌  考虑解牌
				for(int i=0;i<jie.size();i++) {
					if(jie[i]=="PASS") {
						pos=i;
					}
					else if(pos==-1||(jie[pos]!="PASS"&&jie[i]=="TURN")) {
						pos=i;
					}
					else if(pos==-1&&jie[i]=="DOUBLE") {
						pos=i;
					}
				}
				if(pos==-1) {//无牌可出，游戏失败
					cout<<name<<" lost the game.\n";
					a.clear();
					b.clear();
					c.clear();
					d.clear();
					e.clear();
					jie.clear();
					
					loser=id;
					game_over=true;
					
					add(cards.back());
					cards.pop_back();
					add(cards.back());
					cards.pop_back();
					add(cards.back());
					cards.pop_back();
					
					return;
				}
				else {
					cout<<name<<" used "<<jie[pos]<<",now p="<<p<<".\n";
					if(jie[pos]=="PASS") {
						jie.erase(jie.begin()+pos);
						
						add(cards.back());
						cards.pop_back();
						return;
					}
					else if(jie[pos]=="TURN") {
						re_turn=!re_turn;
						jie.erase(jie.begin()+pos);
						
						add(cards.back());
						cards.pop_back();
						return;
					}
					else {
						if(re_turn) {
							add_double(pre);
							jie.erase(jie.begin()+pos);
							
							add(cards.back());
							cards.pop_back();
							return;
						}
						else {
							add_double(nxt);
							jie.erase(jie.begin()+pos);
							
							add(cards.back());
							cards.pop_back();
							return;
						}
					}
				}
			}
		}
	}
};

player players[33];

void add_double(int id) {
	players[id].db=true;
}

int main() {
	cin>>n>>m>>k;
	for(int i=1;i<=n;i++) {
		players[i].init(i);
	}
	string temp;
	for(int i=1;i<=k;i++) {
		cin>>temp;
		cards.push_back(temp);
	}
	reverse(cards.begin(),cards.end());
	for(int T=1;T<=m;T++) {
		cout<<"Round "<<T<<":\n";
		int now=loser;
		while(!game_over) {
			players[now].chu_card();
			if(re_turn) {
				now=players[now].pre;
			}
			else {
				now=players[now].nxt;
			}
		}
		for(int i=1;i<=n;i++) {
			players[i].db=false;
		}
		game_over=false;
		re_turn=false;
		p=0;
	}
}
```
:::
