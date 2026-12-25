纯模拟调了一天发现排序里面少打了两个字符，我已急哭😭。

因为是模拟，数据很小，不用处理时间就能跑的飞快。讲一讲做法和处理方式。细节比较多。

目前已拿下最短解。（没有故意压，按自己正常码风打的）哦不不不不这题无疑是高级的。

---

### 初始化

先将每人筹码初始设置为 $100$。

我们开一个 `in` 数组代表下注，`allin` 数组代表全下（均为 bool 类型）。已经全下和弃牌的不用再在后面判断是否下注，需要判掉。同时我们要维护一个 `cntin` 代表已经下注且未弃牌的人数与 `bet` 代表总投入筹码数。

每一轮开始时，现将这些都设为 $0$。

写一些函数判断当前的牌型（代码中有注释）

---

### 发牌阶段

对于每个牌先开结构体算出其花色和点数，分别 $\div 13$ 和 $\bmod 13$ 即可。（花色 $0$ 代表 $\texttt{A}$ 点，$1$ 代表 $2$ 点，$10$ 代表 $\texttt{J}$ 点，以此类推）

存储一个计数器表示当前在第几张牌，对每个人再单独开结构体存储其两张牌。把五个人的牌都发完之后直接从这个地方找牌堆顶亮出的牌即可。

---

### 发牌前下注阶段

细节 $1$：判断每个人之前还有没有剩筹码再判断是否下注。这一段细节比较少，基本没有其他细节。

第一位：判断底牌花色是否相同与筹码数量是否 $\ge 15$。

第二位：判断底牌是否为双 $\texttt{A}$ 或筹码数量是否 $\ge 15$。

第三位：判断底牌是否含有 $\texttt{A}$ 或者差值是否 $<3$。
因为已经判过 $\texttt{A}$ 了所以这里不用把 $\texttt{A}$ 当做 $0$ 和 $13$ 判两次。

第四位：判断底牌是否含有 $\texttt{A}$ 或者 $J$ 以上的牌。注意因为我们 $\texttt{A}$ 存的是 $0$ 需要单独判。（其实 $\texttt{A}$ 存 $13$ 会简单不少）

第五位：判断 `cntin` 是否 $=1$ 即可。

可以发现由于第五位的存在， `cntin` 只可能 $=0$ 或者 $\ge 2$。把 $0$ 先判掉防止之后计算 $bet$ 时数组越界。

细节 $2$：之后因为没有这个性质我们在 `cntin` 每次可能减少时都要判断它是否 $=1$ 导致剩下的人直接胜利。判断胜利时直接找出唯一一个剩下的人让其获得所有筹码即可。

---

### 发牌下注阶段

第一位：直接跟注。

第二位：先判断目前是否大于一对，用 `judge` 函数即可。写了函数判断是否差一张顺子和差一张同花（有注释），判完存在就跟注，不存在就弃牌。

第三位：先判断公共牌点数相同再判断是否在自己的底牌中存在。

第四位：判断最大点数是否 $\ge$ 公共牌的最大点数。（$=$ 即能组成对子。细节 $3$：此处 $\texttt{A}$ 要当 $13$ 处理。）

第五位：直接下注。

---

### 第三轮下注

第一位：直接使用 `judge` 判断是否比对子大即可。

第二位：判断公共牌是否差一张同花。重新打一遍。

第三位：直接跟注。

第四位：先用 `judge` 判断是否不比三条差，如果组不成三条及以上再将翻出的五张牌进行排序判断。（由于第五个人一定下注，不影响结果，可以直接排序）

第五位：直接下注。

最后让牌型价值最高的获得所有筹码。

细节 $4$：在牌型相同时，编号大的获得所有筹码。

---

### 代码

前面没说的都写注释里了。

```cpp
#include<bits/stdc++.h>
using namespace std;
struct card{
	int dot,clr;/*点数，颜色*/ 
	bool operator<(const card&b)const{
		return (dot?dot:13) < (b.dot?b.dot:13);/*从小到大排序，对于0单独排*/ 
	}
}cd[20];/*卡牌集合*/ 
struct player{
	card x,y;/*每个人的两张底牌*/ 
}p[20];/*玩家集合*/
int t/*轮数*/,x/*牌权值*/,c[20]/*每个人的筹码数*/,j/*目前发到哪一张牌*/,bet/*总投入筹码数*/,cntin/*已经下注且未弃牌的人数*/,cdot[20]/*判断点数集合*/,cclr[20]/*判断颜色集合*/;bool in[20]/*每个玩家是否下注*/,allin[20]/*每个玩家是否全下*/;
//以下的u,v代表现在判断u号玩家，已经翻开了v张牌 
void clrdot(){//清除所有计算过的点数 
	for(int i = 0;i < 13;i++) cdot[i] = 0;
}
void adddot(int u,int v){//增加点数 
	cdot[p[u].x.dot]++,cdot[p[u].y.dot]++;
	for(int i = 0;i < v;i++) cdot[cd[i + j].dot]++;
}
void clrclr(){//清除所有计算过的颜色 
	for(int i = 0;i < 4;i++) cclr[i] = 0;
}
void addclr(int u,int v){//增加颜色 
	cclr[p[u].x.clr]++,cclr[p[u].y.clr]++;
	for(int i = 0;i < v;i++) cclr[cd[i + j].clr]++;
}
int mxx(int u,int v){
	adddot(u,v);
	if(cdot[0]) return 13;//先判断A 
	for(int i = 12;i;i--){
		if(cdot[i]) return i;//点数存在直接返回 
	}
	return 0;
}
int dui(int u,int v){
	adddot(u,v);
	if(cdot[0] > 1) return 13;//先判断A 
	for(int i = 12;i;i--){
		if(cdot[i] > 1) return i;//点数计数>=2返回 
	}
	return 0;
}
int thr(int u,int v){//判断三条最大关键值 
	adddot(u,v);
	if(cdot[0] > 2) return 13;//先判断A 
	for(int i = 12;i;i--){
		if(cdot[i] > 2) return i;//点数计数>=3返回 
	}
	return 0;
}
int shun(int u,int v){//判断顺子最大关键值 
	adddot(u,v);
	for(int i = 13;i >= 4;i--){
		if(cdot[i % 13] && cdot[i - 1] && cdot[i - 2] && cdot[i - 3] && cdot[i - 4]) return i;//对于一个点数找到它以及它下面4个点数的牌是否都有即可。注意13是A要单独处理。 
	}
	return 0;
}
int tong(int u,int v){//判断同花最大关键值 
	addclr(u,v);
	for(int i = 0;i < 4;i++){
		if(cclr[i] > 4){//颜色计数>=5查找最大值
			//因为同花最多只有一组所以不用判断其他的 
			//找到最大的同色牌 
			if(p[u].x.clr == i) cdot[p[u].x.dot]++;
			if(p[u].y.clr == i) cdot[p[u].y.dot]++;
			for(int k = 0;k < v;k++){
				if(cd[k + j].clr == i) cdot[cd[k + j].dot]++;
			}
			if(cdot[0]) return 13;//先判断A 
			for(int i = 12;i;i--){
				if(cdot[i]) return i;//同色点数存在直接返回 
			}
		}
	}
	return 0;
}
bool jshun(int u,int v){//判断是否差一张牌顺子 
	adddot(u,v);
	for(int i = 13;i >= 4;i--){
		if((cdot[i % 13]?1:0) + (cdot[i - 1]?1:0) + (cdot[i - 2]?1:0) + (cdot[i - 3]?1:0) + (cdot[i - 4]?1:0) > 3) return 1;// 对于一个点数找到它以及它下面4个点数的牌是否有4张即可
	}
	return 0;
}
bool jtong(int u,int v){//判断是否差一张牌同花 
	addclr(u,v);
	for(int i = 0;i < 4;i++){
		if(cclr[i] > 3) return 1;//找到一个有4个同花色的点 
	}
	return 0;
}
int judge(int u,int v){//判断价值 
	//先按牌型顺序：同花->顺子->三条->对子->单牌
	//用一个较大值（100）乘以牌型价值，再加上关键牌价值 
	int ans = mxx(u,v),x;
	clrdot();
	if(x = tong(u,v)) ans = 400 + x;
	clrclr();
	clrdot();
	if(ans < 400 && (x = shun(u,v))) ans = 300 + x;
	clrdot();
	if(ans < 300 && (x = thr(u,v))) ans = 200 + x;
	clrdot();
	if(ans < 200 && (x = dui(u,v))) ans = 100 + x;
	clrdot();
	return ans;
}
int chk(){//找到剩下的的下注的人 
	for(int i = 0;i < 5;i++){
		if(in[i]) return i;
	}
}
void solve(){
	//发牌阶段 
	for(int i = 0;i < 15;i++){
		cin >> x;
		x--;
		cd[i] = {x % 13,x / 13};
	}
	j = bet = cntin = 0;
	for(int i = 0;i < 5;i++){
		in[i] = allin[i] = 0;
		if(c[i]){
			p[i] = {cd[j],cd[j + 1]};
			j += 2;
		}
	}
	//发牌前下注阶段 
	if(c[0] >= 15 && p[0].x.clr == p[0].y.clr) c[0] -= 5,bet += 5,in[0] = 1,cntin++;
	if(c[1] >= 15) c[1] -= 5,bet += 5,in[1] = 1,cntin++;
	else if(c[1] && !p[1].x.dot && !p[1].y.dot) in[1] = allin[1] = 1,bet += c[1],c[1] = 0,cntin++;
	if(c[2] && (!p[2].x.dot || !p[2].y.dot || abs(p[2].x.dot - p[2].y.dot) < 3)){
		in[2] = 1,cntin++;
		if(c[2] >= 15) c[2] -= 5,bet += 5;
		else allin[2] = 1,bet += c[2],c[2] = 0;
	}
	if(c[3] && (!p[3].x.dot || !p[3].y.dot || p[3].x.dot > 10 || p[3].y.dot > 10)){
		in[3] = 1,cntin++;
		if(c[3] >= 15) c[3] -= 5,bet += 5;
		else allin[3] = 1,bet += c[3],c[3] = 0;
	}
	if(c[4] && cntin == 1){
		in[4] = 1,cntin++;
		if(c[4] >= 15) c[4] -= 5,bet += 5;
		else allin[4] = 1,bet += c[4],c[4] = 0;
	}
	if(!cntin) return ;
	//发牌下注阶段 
	if(in[0]) c[0] -= 5,bet += 5;
	if(in[1] && !allin[1] && judge(1,3) < 100){
		bool ok = 0;
		if(jshun(1,3)) ok = 1;
		clrdot();
		if(jtong(1,3)) ok = 1;
		clrclr();
		if(!ok) in[1] = 0,cntin--;
	}
	if(in[1] && !allin[1]) c[1] -= 5,bet += 5;
	if(cntin == 1){
		c[chk()] += bet;
		return ;
	}
	if(in[2] && !allin[2] && ((cd[j].dot == cd[j + 1].dot && cd[j].dot != p[2].x.dot && cd[j].dot != p[2].y.dot) || (cd[j + 2].dot == cd[j + 1].dot && cd[j + 2].dot != p[2].x.dot && cd[j + 2].dot != p[2].y.dot) || (cd[j].dot == cd[j + 2].dot && cd[j].dot != p[2].x.dot && cd[j].dot != p[2].y.dot))) in[2] = 0,cntin--;
	if(in[2] && !allin[2]) c[2] -= 5,bet += 5;
	if(cntin == 1){
		c[chk()] += bet;
		return ;
	}
	if(in[3] && !allin[3] && max((p[3].x.dot?p[3].x.dot:13),(p[3].y.dot?p[3].y.dot:13)) < max((cd[j].dot?cd[j].dot:13),max((cd[j + 1].dot?cd[j + 1].dot:13),(cd[j + 2].dot?cd[j + 2].dot:13)))) in[3] = 0,cntin--;
	if(in[3] && !allin[3]) c[3] -= 5,bet += 5;
	if(cntin == 1){
		c[chk()] += bet;
		return ;
	}
	if(in[4] && !allin[4]) c[4] -= 5,bet += 5;
	//第三轮下注 
	if(in[0] && judge(0,5) < 100) in[0] = 0,cntin--;
	if(in[0]) c[0] -= 5,bet += 5;
	if(cntin == 1){
		c[chk()] += bet;
		return ;
	}
	if(in[1] && !allin[1]){
		bool ok = 0;
		clrclr();
		for(int i = 0;i < 5;i++) cclr[cd[i + j].clr]++;
		for(int i = 0;i < 4;i++){
			if(cclr[i] > 3) ok = 1;
		}
		clrclr();
		if(ok) in[1] = 0,cntin--;
	}
	if(in[1] && !allin[1]) c[1] -= 5,bet += 5;
	if(cntin == 1){
		c[chk()] += bet;
		return ;
	}
	if(in[2] && !allin[2]) c[2] -= 5,bet += 5;
	if(in[3] && !allin[3] && judge(3,5) < 200){
		sort(cd + j,cd + j + 5);
		int x = judge(3,5);
		clrdot();
		if(x - 100 <= (cd[j + 2].dot?cd[j + 2].dot:13)) in[3] = 0,cntin--;
	}
	if(in[3] && !allin[3]) c[3] -= 5,bet += 5;
	if(cntin == 1){
		c[chk()] += bet;
		return ;
	}
	if(in[4] && !allin[4]) c[4] -= 5,bet += 5;
	//判断谁获得筹码 
	int mx = 5;
	for(int i = 0;i < 5;i++){
		if(in[i] && (mx > 4 || judge(i,5) >= judge(mx,5))) mx = i;
	}
	c[mx] += bet;
}
int main(){
	cin >> t; 
	for(int i = 0;i < 5;i++) c[i] = 100;//初始化每人筹码数量 
	while(t--) solve();
	for(int i = 0;i < 5;i++) cout << c[i] << '\n';//输出 
	return 0;
}
```

---

### 总结

是一道考验代码能力的好题。细节比较多（明显没有猪国杀多）。

其难点在于 $\texttt{A}$ 点牌的处理与牌型的判断，几乎没有任何思考难度。

由于我~~高级~~的代码能力，代码长度只有区区5.22K，加完注释也只有5.80K。
