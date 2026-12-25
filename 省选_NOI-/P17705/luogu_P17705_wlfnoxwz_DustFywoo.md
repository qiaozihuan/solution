比赛的时候还是不建议开大模拟，除非你真的是巨佬。

怀念我逝去的一个周末。

## 题意简述

有一个德州扑克改版游戏，有一套自己的规则，然后现在有五个人，每个人都存在自己的一套策略。游戏一共会持续 $T$ 轮，问游戏结束后每个人剩余的钱。

## 需要注意的点

规则其实很明确，如果你不理解，应该是你自己想太少了。

- 一轮游戏分为三个小下注轮，分别是翻牌前下注轮，第一次翻牌下注轮，第二次翻牌下注轮。注意，每一个下注轮都有可能在中途结束，**如果那个下注轮中只剩下一个玩家**。
- 底牌是每个人独自拥有的，公共牌是每个人共享的。
- 要注意同花顺比顺子大，和同花同阶。
- 同阶牌型看关键牌的大小，如果还相同，则最后一人赢。

## 每个人的策略

因为这个策略有点模棱两可，所以讲一下需要注意的地方。

一个共同的地方就是“跟注甚至全下”的意思，这是指在筹码大于等于 $15$ 个时选择跟注，否则就全下。

- 第一个人的策略比较简单，只需要判断他的花色、牌型。
- 第二个人的策略中，他的“再要一张理想牌就能组成顺子或同花”可以考虑枚举没有出现的一张牌，然后判断是否构成顺子或同花。
- 第三个人的策略中“点数差值”指的是牌的数值等级的差值。
- 第四个人在翻牌下注轮中的策略简化来说就是他的底牌的最大牌大小大于等于公共牌的最大牌。
- 第五个人在翻牌前下注轮跟注的前提要求是**有且仅有**一个人下注，也就是在他之前只有一个人没有弃牌。

## 需要实现的函数

因为有些函数封装好可以简化实现，所以还是封装一下。

### 牌值转化

原本给出的是顺序没有很好地反映出 $A$ 的大小，所以我们用一个 $num_{i}$ 表示用 $i$ 来表示的牌的数值等级。

那么 $A$ 自然就是最大，记为 $13$，剩下的则依次往后推。

### 判断牌型

考虑使用一个 `pair` 存牌型，因为它本身就可以比较大小，所以前面存牌型，后面存关键牌大小。

高牌、一对和三条的判断比较简单，麻烦的是顺子和同花。

顺子可以分为两种，即 $A$ 开头的顺子 `A2345` 和剩下的顺子。

`A2345` 的牌值需要特判，其他的就枚举开头牌。

同花则复杂一点，因为同花顺是归为同花的，且它的关键牌判定不一样，所以要先特判同花顺。

而正常的同花可以用桶数组来统计区间内的数的个数，大于等于 $5$ 个就可以组成同花，取最大的作为关键牌即可。

### 玩家结构体

因为我觉得这个封装起来方便调试，所以还是封装了。

具体维护这个玩家的筹码、是否已经无法参赛、是否弃牌、是否全下、底牌和公共牌构成的牌组、最好的牌型。

然后这个结构体其他的函数则是一些个人习惯，比较多余。

### 判断是否中途结束

就是判断是否在还没有翻底牌的时候，就已经只剩一人还没有弃牌了。

注意，就算最后这个人拿到牌的策略是弃牌，可是由于已经只剩他一人，所以所有的赌注都归他。

### 每个人的策略

因为一个人会参加三轮，所以封装一下还是方便调试和阅读的。

## 代码

:::info[代码已折叠]
```
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define FOR(i,a,b) for(int i=(int)(a);i<=(int)(b);i++)
#define V vector
#define pb push_back
const int N=3e5+10,mod=13;
const ll INF=9e18;
int num[53];//每个牌的编号对应的大小 
int onecard(V<int>&vec){//查找牌组中最大的单牌 
	int maxn=-1;
	for(int i:vec) maxn=max(maxn,num[i]);
	return maxn;
}
int paircard(V<int>&vec){//查找牌组中最大的pair，不存在则返回-1 
	V<int>tmp(14,0);
	for(int i:vec) tmp[num[i]]++;
	for(int i=13;i>=1;i--) if(tmp[i]>=2) return i;
	return -1;
}
int trpcard(V<int>&vec){//查找牌组中最大的三条 
	V<int>tmp(14,0);
	for(int i:vec) tmp[num[i]]++;
	for(int i=13;i>=1;i--) if(tmp[i]>=3) return i;
	return -1;
}
int floatcard(V<int>&vec){//查找牌组中最大的顺子的关键牌，无返回-1 
	V<int>tmp(14,0);
	for(int i:vec) tmp[num[i]]++;
	int maxn=-1;
	FOR(i,1,9){
		if(tmp[i]&&tmp[i+1]&&tmp[i+2]&&tmp[i+3]&&tmp[i+4]){
			maxn=max(maxn,i+4);
		}
	}
	if(tmp[13]&&tmp[1]&&tmp[2]&&tmp[3]&&tmp[4]) maxn=max(maxn,4);
	return maxn;
}
int flowercard(V<int>&vec){//出现最大的同花 
	V<int>tmp(53,0);
	//先检查同花顺
	for(int i:vec) tmp[i]++;
	int maxn=-1;
	FOR(j,0,3){//a2345
		if(tmp[1+j*13]&&tmp[2+j*13]&&tmp[3+j*13]&&tmp[4+j*13]&&tmp[5+j*13]){
			return 13;
		}
	}
	FOR(j,0,3){
		int sum=0;
		FOR(i,1+j*13,13+j*13)sum+=tmp[i];
		if(sum<5)continue;
		FOR(i,1+j*13,13+j*13) maxn=max(maxn,tmp[i]?num[i]:-1);
	}
	return maxn;
}
#define pii pair<int,int>
#define mp(x,y) make_pair(x,y)
struct player{
	V<int>cards;
	pii best;//当前拥有的最好的牌组，first表示类型，second表示关键牌大小 
	int nowmoney;
	bool is_alive;//是否存活 
	bool is_quit;//是否退出 
	bool is_full;//是否全下 
	void intt(){
		best=mp(0,0);is_alive=true;is_quit=false;
		is_full=false;
		while(!cards.empty()) cards.pop_back();
	}
	void filled(){nowmoney=0,is_full=true;}
	bool full(){return is_full;}
	void quit(){
		while(!cards.empty()) cards.pop_back();
		is_quit=true;
	}
	void dead(){is_alive=false;quit();}
	bool alive(){return is_alive;}
	bool quiter(){return is_quit;}
	void ender(){
		if(!nowmoney) dead();
	}
	void getbest(){
		int ans=flowercard(cards);
		if(ans!=-1){
			best=mp(5,ans);
			return;
		}
		ans=floatcard(cards);
		if(ans!=-1){
			best=mp(4,ans);
			return;
		}
		ans=trpcard(cards);
		if(ans!=-1){
			best=mp(3,ans);
			return;
		}
		ans=paircard(cards);
		if(ans!=-1){
			best=mp(2,ans);
			return;
		}
		ans=onecard(cards);
		best=mp(1,ans);
	}
}player[6];
int totalmoney;
int nextplayer_alive(int i){
	FOR(j,i+1,5){
		if(player[j].alive()) return j;
	}
	return -1;
}
bool is_end(){
	int tot=0,id=0;
	FOR(i,1,5){
		if(!player[i].quiter()){
			tot++;
			id=i;
		}
	}
	if(tot==1){
		player[id].nowmoney+=totalmoney;
		totalmoney=0;
		return true;
	}else return false;
}
struct TMP{//排序用的临时结构体 
	pii best;
	int id;
	friend bool operator <(const TMP &a,const TMP &b){
		if(a.best!=b.best) return a.best>b.best;
		return a.id>b.id;
	}
}sorttmp[6];
void play1(int round){
	if(player[1].full()||!player[1].alive()||player[1].quiter()){
		return;
	}
	if(round==1){//翻牌前下注轮 
		if(player[1].nowmoney<15){
			player[1].quit();
			return;
		}else{
			int l1=player[1].cards[0],l2=player[1].cards[1];
			bool fl=false;
			FOR(i,0,3){
				if(l1>=1+i*13&&l1<=13+i*13&&l2>=1+i*13&&l2<=13+i*13) fl=true;
			}
			if(fl){
				player[1].nowmoney-=5;
				totalmoney+=5;
			}else{
				player[1].quit();
			}
		}
	}else if(round==2){
		player[1].nowmoney-=5;
		totalmoney+=5;
	}else{
		player[1].getbest();
		if(player[1].best>=mp(2,1)){
			player[1].nowmoney-=5;
			totalmoney+=5;
		}else{
			player[1].quit();
		}
	}
}
void play2(int round){
	if(player[2].full()||!player[2].alive()||player[2].quiter()){
		return;
	}
	if(round==1){
		player[2].getbest();
		if(player[2].nowmoney>=15||player[2].best==mp(2,13)){
			if(player[2].nowmoney>=15){
				player[2].nowmoney-=5;
				totalmoney+=5;
			}else{
				totalmoney+=player[2].nowmoney;
				player[2].filled();
			}
		}else{
			player[2].quit();
		}
	}else if(round==2){
		player[2].getbest();
		if(player[2].best>=mp(2,1)){
			player[2].nowmoney-=5;
			totalmoney+=5;
		}else{
			bool fl=false;
			V<int>lls=player[2].cards;
			bool vis[53]={};
			for(int i:lls) vis[i]=true;
			int tmp;
			FOR(i,1,52){//我直接暴力加进去 
				if(vis[i])continue;
				lls.pb(i);
				tmp=floatcard(lls);
				if(tmp!=-1) fl=true;
				tmp=flowercard(lls);
				if(tmp!=-1) fl=true;
				lls.pop_back();
				if(fl) break;
			}
			if(fl){
				player[2].nowmoney-=5;
				totalmoney+=5;
			}else{
				player[2].quit();
			}
		}
	}else{
		bool fl=false;
		V<int>tmp(53,0);
		FOR(i,2,6) tmp[player[2].cards[i]]++; 
		FOR(i,0,3){
			int sum=0;
			FOR(j,1,13) sum+=tmp[i*13+j];
			if(sum>=4) fl=true;
		}
		if(!fl){
			player[2].nowmoney-=5;
			totalmoney+=5;
		}else{
			player[2].quit();
		}
	}
}
void play3(int round){
	if(player[3].full()||!player[3].alive()||player[3].quiter()){
		return;
	}
	if(round==1){
		if(num[player[3].cards[0]]==13||num[player[3].cards[1]]==13||
		abs(num[player[3].cards[0]]-num[player[3].cards[1]])<3){
			if(player[3].nowmoney<15){
				totalmoney+=player[3].nowmoney;
				player[3].filled();
			}else{
				player[3].nowmoney-=5;
				totalmoney+=5;
			}
		}else{
			player[3].quit();
		}
	}else if(round==2){
		bool fl=false;
		V<int>tmp(14,0);
		FOR(i,2,4) tmp[num[player[3].cards[i]]]++;
		FOR(i,1,13){
			if(tmp[i]>=2){
				if(num[player[3].cards[0]]!=i&&num[player[3].cards[1]]!=i){
					fl=true;
					break;
				}
			}
		}
		if(fl){
			player[3].quit();
		}
		else{
			player[3].nowmoney-=5;
			totalmoney+=5;
		}
	}else{
		player[3].nowmoney-=5;
		totalmoney+=5;
	}
}
void play4(int round){
	if(player[4].full()||!player[4].alive()||player[4].quiter()){
		return;
	}
	if(round==1){
		V<int>tmp(14,0);
		tmp[num[player[4].cards[0]]]++;
		tmp[num[player[4].cards[1]]]++;
		if(tmp[13]>=1||tmp[12]>=1||tmp[11]>=1){
			if(player[4].nowmoney<15){
				totalmoney+=player[4].nowmoney;
				player[4].filled();
			}else{
				player[4].nowmoney-=5;
				totalmoney+=5;
			}
		}else{
			player[4].quit();
		}
	}else if(round==2){
		int maxn1=-1,maxn2=-1;
		FOR(i,0,1) maxn1=max(maxn1,num[player[4].cards[i]]);
		FOR(i,2,4) maxn2=max(maxn2,num[player[4].cards[i]]);
		if(maxn1>=maxn2){
			player[4].nowmoney-=5;
			totalmoney+=5;
		}else{
			player[4].quit();
		}
	}else{
		player[4].getbest();
		if(player[4].best>=mp(3,1)){
			player[4].nowmoney-=5;
			totalmoney+=5;
		}else{
			V<int>tmp;
			FOR(i,2,6) tmp.pb(num[player[4].cards[i]]);
			sort(tmp.begin(),tmp.end(),greater<int>());
			if(player[4].best>=mp(2,1)&&player[4].best.second>tmp[2]){
				player[4].nowmoney-=5;
				totalmoney+=5;
			}else{
				player[4].quit();
			}
		}
	}
}
void play5(int round){
	if(player[5].full()||!player[5].alive()||player[5].quiter()){
		return;
	}
	if(round==1){
		int tot=0;
		FOR(i,1,4) if(player[i].alive()&&!player[i].quiter()) tot++;
		if(tot==1){
			if(player[5].nowmoney<15){
				totalmoney+=player[5].nowmoney;
				player[5].filled();
			}else{
				player[5].nowmoney-=5;
				totalmoney+=5;
			}
		}else{
			player[5].quit();
		}
	}else{
		player[5].nowmoney-=5;
		totalmoney+=5;
	}
}
int readcard[16];
signed main(){
	ios::sync_with_stdio(false);cin.tie(0);cout.tie(0);
	num[1]=num[14]=num[27]=num[40]=13;
	FOR(i,1,12) num[i+1]=num[i+1+13]=num[i+1+26]=num[i+1+39]=i;
	int T;cin>>T;
	FOR(i,1,5){
		player[i].intt();
		player[i].nowmoney=100;
	}
	while(T--){
		totalmoney=0;
		FOR(i,1,5){
			if(player[i].alive()){
				player[i].intt();
			}else player[i].quit();
		}
		FOR(i,1,15)cin>>readcard[i];
		int nowplayer=nextplayer_alive(0);
		V<int>playerid;
		playerid.pb(nowplayer);
		while(nextplayer_alive(nowplayer)!=-1){
			nowplayer=nextplayer_alive(nowplayer);
			playerid.pb(nowplayer);
		}
		if((int)playerid.size()==1)continue;
		int cnt=0;
		for(int id:playerid){
			player[id].cards.pb(readcard[++cnt]);
			player[id].cards.pb(readcard[++cnt]);
		}
		for(int id:playerid){
			if(id==1) play1(1);
			else if(id==2) play2(1);
			else if(id==3) play3(1);
			else if(id==4) play4(1);
			else play5(1);
			if(is_end()) break;
		}
		if(is_end()) continue;
		for(int id:playerid){
			if(player[id].quiter())continue;
			player[id].cards.pb(readcard[cnt+1]);
			player[id].cards.pb(readcard[cnt+2]);
			player[id].cards.pb(readcard[cnt+3]);
		}
		cnt+=3;
		for(int id:playerid){
			if(player[id].quiter())continue;
			if(id==1) play1(2);
			else if(id==2) play2(2);
			else if(id==3) play3(2);
			else if(id==4) play4(2);
			else play5(2);
			if(is_end()) break;
		}
		if(is_end())continue;
		for(int id:playerid){
			if(player[id].quiter())continue;
			player[id].cards.pb(readcard[cnt+1]);
			player[id].cards.pb(readcard[cnt+2]);
		}
		for(int id:playerid){
			if(player[id].quiter())continue;
			if(id==1) play1(3);
			else if(id==2) play2(3);
			else if(id==3) play3(3);
			else if(id==4) play4(3);
			else play5(3);
			if(is_end()) break;
		}
		if(is_end())continue;
		cnt=0;
		for(int id:playerid){
			if(player[id].quiter()) continue;
			player[id].getbest();
			sorttmp[++cnt]={player[id].best,id};
		}
		sort(sorttmp+1,sorttmp+1+cnt);
		int id=sorttmp[1].id;
		player[id].nowmoney+=totalmoney;
		totalmoney=0;
		FOR(i,1,5) player[i].ender();
	}
	FOR(i,1,5) cout<<player[i].nowmoney<<"\n";
	return 0;
}

```
::::
