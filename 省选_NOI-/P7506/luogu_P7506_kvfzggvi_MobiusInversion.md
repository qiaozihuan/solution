## 题解：[P7506 「Wdsr-2.5」琪露诺的算数游戏](https://www.luogu.com.cn/problem/P7506)

蒟蒻的第一篇蓝题题解。

[珍爱生命，远离大模拟。](https://www.luogu.com.cn/record/list?pid=P7506&user=1397333&page=1)

感谢 [xiaozhengguoaaa](https://www.luogu.com.cn/user/1421829) 帮忙改进了代码的时间复杂度，避免了 RE 的可能。

### update

+ $2026$ 年 $8$ 月 $6$ 日：怎么降蓝了/ll

### 思路

好了言归正传，我们来写一下这道题。

#### 基本变量

结构体 `Player` 中存储了每一位玩家的信息，包括名字和各种牌。`card[]` 的作用是存储牌堆，`tmp` 是牌堆的指针，表示下一张牌要拿牌堆中的第几位。

考虑到玩纸牌时需要频繁删除纸牌，这里使用了较为高效的 `vector`，~~不然大概率就会像我刚开始一样 TLE~~。

```cpp
const int N=32,K2=3e5+4;
int n,m,k;
struct Player{
	string name;//玩家名字
    //基本牌
	vector<string> a;//表示加法牌
	vector<string> b;//表示减法牌
	vector<string> c;//表示乘法牌
	vector<string> d;//表示除法牌
	vector<string> e;//表示固定牌
    //解牌
	vector<string> j;//表示解牌
}a[N];
//卡排堆        卡牌堆指针
string card[K2];int tmp=1; 
``````

还有一些其他比较重要的：

+ `now` 表示当前需要出牌的玩家。
+ `p` 题目中所说的 $p$ 的值，注意每轮开始时要初始化为 $0$。
+ `turn` 考虑到有 $\tt{TURN}$ 牌会改变玩家出牌顺序，所以下一位出牌人要通过 `turn` 计算，同样注意每轮开始时要初始化为 $1$。
+  `st` 表示当前玩家是否被施加了 $\tt{DOUBLE}$ 效果，同样注意每轮开始时要初始化为 $0$。 
```cpp
int now=1;
int p=0,turn=1;
bool st=0;
``````

#### 输入

第一行直接按题目要求输入即可。

对于每一位玩家的信息，名字直接输入，卡牌来一个就调用一次 `add()`，把牌加入进去。

卡牌堆直接输入。

```cpp
cin>>n>>m>>k;
for(int i=1;i<=n;i++){
    cin>>a[i].name;
    string ca;
    for(int j=1;j<=3;j++){cin>>ca;add(ca,i);}
}
for(int i=1;i<=k;i++){
    cin>>card[i];
}
``````

然后我们顺手写一下 `add()` 函数。

如果牌是以 `A` 开头的，那么它一定是加法牌；如果是 `B` 开头，它一定是减法牌，以此类推。

但是要注意的是当牌以 `D` 开头时有可能也是解牌中的 $\tt{DOUBLE}$ 牌，所以要特判一下。

```cpp
void add(string ca,int idx){
	if(ca[0]=='A') a[idx].a.push_back(ca);
	else if(ca[0]=='B') a[idx].b.push_back(ca);
	else if(ca[0]=='C') a[idx].c.push_back(ca);
	else if(ca[0]=='D'&&ca!="DOUBLE") a[idx].d.push_back(ca);
	else if(ca[0]=='E') a[idx].e.push_back(ca);
	else a[idx].j.push_back(ca);
}
``````

#### 核心部分：模拟出牌过程

首先写好大框架：

```cpp
for(int T=1;T<=m;T++){
	int p=0,turn=1;
    //turn-->1-->顺时针
    //turn-->-1-->逆时针
	bool st=0;
	printf("Round %d:\n",T);
	while(1){
		if(!st){
          ...
		}else{
          ...
		}
		if(p>99){
			printf("%s lost the game.\n",a[now].name.c_str());
			clean(now);
			add(card[tmp++],now);
            add(card[tmp++],now);
            add(card[tmp++],now);
			break;
		}else{
			add(card[tmp++],now);
			now+=turn;
			if(now>n) now=1;
			if(now<1) now=n;
		}
	}
}
``````

第一层循环表示共有 $m$ 轮，第二层 `while(1)` 去模拟每一回合。

在每一回合中，根据题意，会有两种不同的情况，分别是有 $\tt{DOUBLE}$ 效果和无 $\tt{DOUBLE}$ 效果，需要分类讨论。

最后进行判断，如果这一轮结束后 $p>99$，说明当前 `now` 玩家输了，直接输出，然后用 `clean()` 把当前玩家剩下的所有手牌丢弃，再连续拿 $3$ 张后结束这一轮。如果这一轮 $p\le 99$ 就继续游戏，当前玩家拿一张牌，将 `now` 指向下一位玩家。

然后 `clean()` 也比较好写，直接用 `vector` 里自带的函数即可：

```cpp
void clean(int i){
	a[i].a.clear();
	a[i].b.clear();
	a[i].c.clear();
	a[i].d.clear();
	a[i].e.clear();
	a[i].j.clear();
}
``````

接下来是模拟无 $\tt{DOUBLE}$ 效果时的出牌策略。

```cpp
//对于 d 的取值：
// 1-->加法牌
// 2-->减法牌
// 3-->乘法牌
// 4-->除法牌
// 5-->固定牌
int idx=-1,d,maxp=-1e9;
for(int i=0;i<a[now].c.size();i++){
	if(check(p,a[now].c[i])>maxp&&check(p,a[now].c[i])<=99){
		maxp=check(p,a[now].c[i]);idx=i;d=3;
	}
}
for(int i=0;i<a[now].a.size();i++){
	if(check(p,a[now].a[i])>maxp&&check(p,a[now].a[i])<=99){
		maxp=check(p,a[now].a[i]);idx=i;d=1;
	}
}
for(int i=0;i<a[now].b.size();i++){
	if(check(p,a[now].b[i])>maxp&&check(p,a[now].b[i])<=99){
		maxp=check(p,a[now].b[i]);idx=i;d=2;
	}
}
for(int i=0;i<a[now].d.size();i++){
	if(check(p,a[now].d[i])>maxp&&check(p,a[now].d[i])<=99){
		maxp=check(p,a[now].d[i]);idx=i;d=4;
	}
}
for(int i=0;i<a[now].e.size();i++){
	if(check(p,a[now].e[i])>maxp&&check(p,a[now].e[i])<=99){
		maxp=check(p,a[now].e[i]);idx=i;d=5;
	}
}
if(maxp==-1e9){
	sort(a[now].j.begin(),a[now].j.end(),ckp);
	bool fid=0;
	for(int i=0;i<a[now].j.size();i++){
		printf("%s used %s,now p=%d.\n",a[now].name.c_str(),a[now].j[i].c_str(),p);
		if(a[now].j[i]=="TURN") turn=-turn;
		if(a[now].j[i]=="DOUBLE") st=1;
		a[now].j.erase(a[now].j.begin()+i);
		fid=1;
		break;
	}
	if(!fid){
		p=100;
	}
}else{
	if(d==1){
		printf("%s used %s,now p=%d.\n",a[now].name.c_str(),a[now].a[idx].c_str(),check(p,a[now].a[idx]));
		p=check(p,a[now].a[idx]);
		a[now].a.erase(a[now].a.begin()+idx);
	}else if(d==2){
		printf("%s used %s,now p=%d.\n",a[now].name.c_str(),a[now].b[idx].c_str(),check(p,a[now].b[idx]));
		p=check(p,a[now].b[idx]);
		a[now].b.erase(a[now].b.begin()+idx);
	}else if(d==3){
		printf("%s used %s,now p=%d.\n",a[now].name.c_str(),a[now].c[idx].c_str(),check(p,a[now].c[idx]));
		p=check(p,a[now].c[idx]);
		a[now].c.erase(a[now].c.begin()+idx);
	}else if(d==4){
		printf("%s used %s,now p=%d.\n",a[now].name.c_str(),a[now].d[idx].c_str(),check(p,a[now].d[idx]));
		p=check(p,a[now].d[idx]);
		a[now].d.erase(a[now].d.begin()+idx);
	}else if(d==5){
		printf("%s used %s,now p=%d.\n",a[now].name.c_str(),a[now].e[idx].c_str(),check(p,a[now].e[idx]));
		p=check(p,a[now].e[idx]);
		a[now].e.erase(a[now].e.begin()+idx);
	}
}
``````

按照题意，我们要让 $p$ 最大化，且不能超过 $99$，所以我们就把所有的基础牌遍历一遍，找到最符合条件的方案，用 `idx` 和 `d` 记录。

如果说没有找到符合题意的方案，即 `maxp` 还是 `-1e9`，就考虑使用解牌，需要注意的是解牌是有考虑的优先顺序的，所以要先排序，然后找出一张解牌，并且如果解牌是 $\tt{TURN}$ 或 $\tt{DOUBLE}$ 时还要考虑出牌顺序的转变和 $\tt{DOUBLE}$ 效果的施加。如果解牌都救不了，那就是不可药救了，直接把 $p$ 变成 $100$ 就行。

如果说找到符合题意的方案了之后就输出，按照 `d` 的取值判断是哪种牌，然后输出，最后用 `vector` 里自带的 `erase()` 函数清除这张牌。

接下来我们写一下 `check` 函数：

```cpp
int check(int p,string str){
	int ans=0;
	if(str=="A1") ans=p+1;
	else if(str=="A2") ans=p+2;
	else if(str=="A5") ans=p+5;
	else if(str=="A9") ans=p+9;
	else if(str=="A19") ans=p+19;
	else if(str=="A49") ans=p+49;
	else if(str=="A99") ans=p+99;
	else if(str=="B1") ans=p-1;
	else if(str=="B9") ans=p-9;
	else if(str=="B19") ans=p-19;
	else if(str=="C2") ans=p*2;
	else if(str=="D2"){
		if(p>=0){
			ans=p/2;
		}else{
			if(p%2==0) ans=p/2;
			else ans=0-(abs(p)/2+1);
		}
	}else if(str=="E0") ans=0;
	else if(str=="E49") ans=49;
	else if(str=="E99") ans=99;
	else ans=p;//说明是解牌
	return ans;
}
``````

它的主要作用为计算取当前牌对 $p$ 的影响，直接按照牌的类型判断即可，需要注意的是 `C++` 在除以负数是向零取整的，所以在 $\tt{D2}$ 时要特判一下。

接下来是重载 `sort()` 的 `ckp` 函数：

```cpp
bool ckp(string a,string b){
	if(a=="PASS"&&b=="TURN") return 1;
	if(a=="PASS"&&b=="DOUBLE") return 1;
	if(a=="TURN"&&b=="DOUBLE") return 1;
	return 0;
}
``````

根据题意，$\tt{PASS}$ 优先考虑，$\tt{TURN}$ 其次，最后是 $\tt{DOUBLE}$。

然后是被施加 $\tt{DOUBLE}$ 效果时的策略：

```cpp
sort(a[now].j.begin(),a[now].j.end(),ckp);
bool fid=0;
for(int i=0;i<a[now].j.size();i++){
	printf("%s used %s,now p=%d.\n",a[now].name.c_str(),a[now].j[i].c_str(),p);
	if(a[now].j[i]=="TURN") turn=-turn;
	if(a[now].j[i]=="DOUBLE") st=1;
	a[now].j.erase(a[now].j.begin()+i);
	fid=1;
	break;
}
if(!fid){
int idx=-1,d,minp=1e9;
for(int i=0;i<a[now].d.size();i++){
	if(check(p,a[now].d[i])<minp&&check(p,a[now].d[i])<=99){
		minp=check(p,a[now].d[i]);idx=i;d=4;
	}
}
for(int i=0;i<a[now].b.size();i++){
	if(check(p,a[now].b[i])<minp&&check(p,a[now].b[i])<=99){
		minp=check(p,a[now].b[i]);idx=i;d=2;
	}
}
for(int i=0;i<a[now].a.size();i++){
	if(check(p,a[now].a[i])<minp&&check(p,a[now].a[i])<=99){
		minp=check(p,a[now].a[i]);idx=i;d=1;
	}
}
for(int i=0;i<a[now].c.size();i++){
	if(check(p,a[now].c[i])<minp&&check(p,a[now].c[i])<=99){
		minp=check(p,a[now].c[i]);idx=i;d=3;
	}
}
for(int i=0;i<a[now].e.size();i++){
	if(check(p,a[now].e[i])<minp&&check(p,a[now].e[i])<=99){
		minp=check(p,a[now].e[i]);idx=i;d=5;
	}
}
if(minp!=1e9){
	if(d==1){
		printf("%s used %s,now p=%d.\n",a[now].name.c_str(),a[now].a[idx].c_str(),check(p,a[now].a[idx]));
		p=check(p,a[now].a[idx]);
		a[now].a.erase(a[now].a.begin()+idx);
	}else if(d==2){
		printf("%s used %s,now p=%d.\n",a[now].name.c_str(),a[now].b[idx].c_str(),check(p,a[now].b[idx]));
		p=check(p,a[now].b[idx]);
		a[now].b.erase(a[now].b.begin()+idx);
	}else if(d==3){
		printf("%s used %s,now p=%d.\n",a[now].name.c_str(),a[now].c[idx].c_str(),check(p,a[now].c[idx]));
		p=check(p,a[now].c[idx]);
		a[now].c.erase(a[now].c.begin()+idx);
	}else if(d==4){
		printf("%s used %s,now p=%d.\n",a[now].name.c_str(),a[now].d[idx].c_str(),check(p,a[now].d[idx]));
		p=check(p,a[now].d[idx]);
		a[now].d.erase(a[now].d.begin()+idx);
	}else if(d==5){
		printf("%s used %s,now p=%d.\n",a[now].name.c_str(),a[now].e[idx].c_str(),check(p,a[now].e[idx]));
		p=check(p,a[now].e[idx]);
		a[now].e.erase(a[now].e.begin()+idx);
	}
	st=0;
	add(card[tmp++],now);
	int idx=-1,d,maxp=-1e9;
	for(int i=0;i<a[now].c.size();i++){
		if(check(p,a[now].c[i])>maxp&&check(p,a[now].c[i])<=99){
			maxp=check(p,a[now].c[i]);idx=i;d=3;
		}
	}
	for(int i=0;i<a[now].a.size();i++){
		if(check(p,a[now].a[i])>maxp&&check(p,a[now].a[i])<=99){
			maxp=check(p,a[now].a[i]);idx=i;d=1;
		}
	}
	for(int i=0;i<a[now].b.size();i++){
		if(check(p,a[now].b[i])>maxp&&check(p,a[now].b[i])<=99){
			maxp=check(p,a[now].b[i]);idx=i;d=2;
		}
	}
	for(int i=0;i<a[now].d.size();i++){
		if(check(p,a[now].d[i])>maxp&&check(p,a[now].d[i])<=99){
			maxp=check(p,a[now].d[i]);idx=i;d=4;
		}
	}
	for(int i=0;i<a[now].e.size();i++){
		if(check(p,a[now].e[i])>maxp&&check(p,a[now].e[i])<=99){
			maxp=check(p,a[now].e[i]);idx=i;d=5;
		}
	}
	if(maxp!=-1e9){
		if(d==1){
			printf("%s used %s,now p=%d.\n",a[now].name.c_str(),a[now].a[idx].c_str(),check(p,a[now].a[idx]));
			p=check(p,a[now].a[idx]);
			a[now].a.erase(a[now].a.begin()+idx);
		}else if(d==2){
			printf("%s used %s,now p=%d.\n",a[now].name.c_str(),a[now].b[idx].c_str(),check(p,a[now].b[idx]));
			p=check(p,a[now].b[idx]);
			a[now].b.erase(a[now].b.begin()+idx);
		}else if(d==3){
			printf("%s used %s,now p=%d.\n",a[now].name.c_str(),a[now].c[idx].c_str(),check(p,a[now].c[idx]));
			p=check(p,a[now].c[idx]);
			a[now].c.erase(a[now].c.begin()+idx);
		}else if(d==4){
			printf("%s used %s,now p=%d.\n",a[now].name.c_str(),a[now].d[idx].c_str(),check(p,a[now].d[idx]));
			p=check(p,a[now].d[idx]);
			a[now].d.erase(a[now].d.begin()+idx);
		}else if(d==5){
			printf("%s used %s,now p=%d.\n",a[now].name.c_str(),a[now].e[idx].c_str(),check(p,a[now].e[idx]));
			p=check(p,a[now].e[idx]);
			a[now].e.erase(a[now].e.begin()+idx);
		}
	}else{
		sort(a[now].j.begin(),a[now].j.end(),ckp);
		bool fib=0;
		for(int i=0;i<a[now].j.size();i++){
			printf("%s used %s,now p=%d.\n",a[now].name.c_str(),a[now].j[i].c_str(),p);
			if(a[now].j[i]=="TURN") turn=-turn;
			if(a[now].j[i]=="DOUBLE") st=1;
			a[now].j.erase(a[now].j.begin()+i);
			fib=1;
			break;
		}
		if(!fib){
			p=100;
		}
	}
}else{
	p=100;
}
``````

不难发现和没有 $\tt{DOUBLE}$ 效果是差不多的，只是取牌顺序变了。

首先优先考虑使用解牌，这里要注意的是 `st` 依然要为 $1$，因为 $\tt{DOUBLE}$ 效果被施加到了下一位玩家身上。如果没有解牌，那就尝试去最小化 $p$，按照题意模拟即可，如果能出牌，**那此时就取消了 $\tt{DOUBLE}$ 效果**，再按照没有 $\tt{DOUBLE}$ 效果时的策略进行出牌，即最大化 $p$，注意出牌前要先抓牌。

接下来你就会发现，蓝色大模拟就这么简简单单地被战胜了！
