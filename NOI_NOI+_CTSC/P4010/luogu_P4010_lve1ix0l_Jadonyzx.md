被大模拟题单骗过来的。

首先显然可以组合数算出一共有多少种情况。

可以爆搜出有多少种情况会胜利。

这样是 30 分的。

我们注意到一副手牌的数量是小于 3000000 的，因此可以爆搜出所有手牌，然后整体排序。

排序完全超时怎么办。

~~注意到楼下题解的哈希~~我们给每一副手牌一个哈希值，使得所有手牌按哈希值排序。

具体的，一副牌比较时最多使用一个牌型，五个点数和一个花色，按这个规则哈希即可，具体看代码。

那么怎么算答案呢？

我们可以搜出两人所有可能的牌型，存在两个数组里。

然后我们排序后双指针，每次加入所有小于当前枚举的小 Y 的牌组。

这个时候出现了一个问题，如果手牌重复了怎么办？

容斥原理！

每次加入一个小 Z 的卡组时枚举它的全部子集，经过哈希后更新该子集的计数器。

那么加入小 Y 的卡组时同样枚举子集，如果子集大小为奇数，那么容斥系数为 1，否则为 -1。

结果一交还是超时，发现只有 n=1 会超时，打表打出 52 种情况即可。

直接砍下 QOJ [最优解](https://qoj.ac/submission/1467401)。


```cpp
#include<bits/stdc++.h>
#include<ext/pb_ds/assoc_container.hpp>
#include<ext/pb_ds/hash_policy.hpp>
#define int long long
#define ull long long
#define vector basic_string
#define cd pair<int,int>
#define fi first
#define se second
using namespace __gnu_pbds;
using namespace std;
const int base=13*13*13*13*13*4;
const int N=3000000;
const int base2=60;
inline ull C(int down,int up){
	ull res=1;
	for(int i=1;i<=up;++i)res=res*(down-i+1)/i;
	return res;
}
inline int calc(cd aaa[5]){
	cd a[5];for(int i=0;i<5;++i)a[i]=aaa[i];
	sort(a,a+5);
	bool th=1,sz=1,spj=0;
	for(int i=0;i<5;++i)if(a[i].se!=a[0].se)th=0;
	for(int i=0;i<5;++i)if(a[i].fi!=a[0].fi+i)sz=0;
	if(a[0].fi==0&&a[1].fi==1&&a[2].fi==2&&a[3].fi==3&&a[4].fi==12)spj=1;
	if(th&&sz)return 8*base+a[4].fi*4+a[4].se;
	if(th&&spj)return 8*base+3*4+a[3].se;
	if(a[0].fi==a[3].fi||a[1].fi==a[4].fi)return 7*base+a[2].fi;
	if(a[0].fi==a[2].fi&&a[3].fi==a[4].fi)return 6*base+a[2].fi;
	if(a[2].fi==a[4].fi&&a[0].fi==a[1].fi)return 6*base+a[2].fi;
	int superczs=0;
	for(int i=4;i>=0;--i)superczs=superczs*13+a[i].fi;
	superczs=superczs*4+a[4].se;
	if(th)return 5*base+superczs;
	if(sz)return 4*base+a[4].fi*4+a[4].se;
	if(spj)return 4*base+3*4+a[3].se;
	if(a[0].fi==a[2].fi||a[1].fi==a[3].fi||a[2].fi==a[4].fi)return 3*base+a[2].fi;
	int superczr=0,cnt=0,col=-1,vis[5];memset(vis,0,sizeof(vis));
	for(int i=3;i>=0;--i)if(a[i].fi==a[i+1].fi){
		superczr=superczr*13+a[i].fi;
		if(col==-1)col=a[i+1].se;
		++cnt;vis[i]=vis[i+1]=1;
	}
	for(int i=4;i>=0;--i)if(!vis[i])superczr=superczr*13+a[i].fi;
	superczr=superczr*4+col;
	if(cnt==2)return 2*base+superczr;
	if(cnt==1)return base+superczr;
	return superczs;
}
cd cur[5],card[55];
int n,vis[55],player,cnt1,cnt2;
struct data{
	int a[5],hsh;
	inline bool operator <(const data &czs){return hsh<czs.hsh;}
	inline bool operator <=(const data &czs){return hsh<=czs.hsh;}
	inline void sort(){std::sort(a,a+5);return;}
}A[N],B[N];
int fenzi,fenmu;bool VIS[53];
inline void dfs(int now,int lst){
	if(now==5){
		if(player==1){
			++cnt1;
			for(int i=0;i<5;++i)A[cnt1].a[i]=cur[i].fi*4+cur[i].se;
			A[cnt1].sort();
			A[cnt1].hsh=calc(cur);
		}
		else{
			++cnt2;
			for(int i=0;i<5;++i)B[cnt2].a[i]=cur[i].fi*4+cur[i].se;
			B[cnt2].sort();
			B[cnt2].hsh=calc(cur);
		}
		return;
	}
	for(int i=lst;i<52;++i)if(!VIS[i]){
		VIS[i]=1;
		cur[now]=card[i];
		dfs(now+1,i);
		VIS[i]=0;
	}
	return;
}
cc_hash_table<ull,ull>buk;
inline ull HASH(vector<cd>S){
	sort(S.begin(),S.end());
	ull superczs=0;
	for(auto i:S){
		int val=i.fi*4+i.se+1;
		superczs=superczs*base2+val;
	}
	return superczs;
}
inline void insertA(data S){
	vector<cd>IOI;S.sort();
	for(int i=0;i<(1<<5);++i){
		IOI.clear();
		for(int j=0;j<5;++j)
			if(i>>j&1)
				IOI.push_back(card[S.a[j]]);
		ull val=HASH(IOI);
		fenzi+=buk[val]*((__builtin_popcountll(i)&1)?-1:1);
	}
	return;
}
inline void insertB(data S){
	vector<cd>IOI;S.sort();int tot=0;
	for(int i=0;i<(1<<5);++i){
		IOI.clear();
		for(int j=0;j<5;++j)
			if(i>>j&1)
				IOI.push_back(card[S.a[j]]);
		ull val=HASH(IOI);++buk[val];
	}
	return;
}
int Tot[base*10];
data NOI[base*10];
signed main(){
	ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
	cin>>n;fenmu=C(52-n-(n-1),10-n-(n-1))*C(10-n-(n-1),5-n);
	for(int i=0;i<52;++i)card[i]={i/4,i&3};
	for(int i=0;i<n;++i)cin>>cur[i].fi>>cur[i].se;
	if(n==1){
		string ans;
		if(cur[0].fi==1&&cur[0].se==1)ans="926544901/1503260220";
		if(cur[0].fi==1&&cur[0].se==2)ans="78752668663/127777118700";
		if(cur[0].fi==1&&cur[0].se==3)ans="78749280517/127777118700";
		if(cur[0].fi==1&&cur[0].se==4)ans="78745892371/127777118700";
		if(cur[0].fi==2&&cur[0].se==1)ans="114498371/254705220";
		if(cur[0].fi==2&&cur[0].se==2)ans="34463868101/76666271220";
		if(cur[0].fi==2&&cur[0].se==3)ans="6892775719/15333254244";
		if(cur[0].fi==2&&cur[0].se==4)ans="4923412727/10952324460";
		if(cur[0].fi==3&&cur[0].se==1)ans="2775667183/6084624700";
		if(cur[0].fi==3&&cur[0].se==2)ans="3885918291/8518474580";
		if(cur[0].fi==3&&cur[0].se==3)ans="555131351/1216924940";
		if(cur[0].fi==3&&cur[0].se==4)ans="3885920623/8518474580";
		if(cur[0].fi==4&&cur[0].se==1)ans="59137589321/127777118700";
		if(cur[0].fi==4&&cur[0].se==2)ans="11827470463/25555423740";
		if(cur[0].fi==4&&cur[0].se==3)ans="11827473961/25555423740";
		if(cur[0].fi==4&&cur[0].se==4)ans="241377091/521539260";
		if(cur[0].fi==5&&cur[0].se==1)ans="44993904082/95832839025";
		if(cur[0].fi==5&&cur[0].se==2)ans="4090338251/8712076275";
		if(cur[0].fi==5&&cur[0].se==3)ans="2646689924/5637225825";
		if(cur[0].fi==5&&cur[0].se==4)ans="1285535333/2738081115";
		if(cur[0].fi==6&&cur[0].se==1)ans="1059776279/2228670675";
		if(cur[0].fi==6&&cur[0].se==2)ans="1302005608/2738081115";
		if(cur[0].fi==6&&cur[0].se==3)ans="45570204227/95832839025";
		if(cur[0].fi==6&&cur[0].se==4)ans="45570212174/95832839025";
		if(cur[0].fi==7&&cur[0].se==1)ans="92255473957/191665678050";
		if(cur[0].fi==7&&cur[0].se==2)ans="92255064367/191665678050";
		if(cur[0].fi==7&&cur[0].se==3)ans="13179291271/27380811150";
		if(cur[0].fi==7&&cur[0].se==4)ans="92255013427/191665678050";
		if(cur[0].fi==8&&cur[0].se==1)ans="93432887437/191665678050";
		if(cur[0].fi==8&&cur[0].se==2)ans="812455423/1666658070";
		if(cur[0].fi==8&&cur[0].se==3)ans="18686448953/38333135610";
		if(cur[0].fi==8&&cur[0].se==4)ans="18686423177/38333135610";
		if(cur[0].fi==9&&cur[0].se==1)ans="47369270656/95832839025";
		if(cur[0].fi==9&&cur[0].se==2)ans="47368909954/95832839025";
		if(cur[0].fi==9&&cur[0].se==3)ans="47368742104/95832839025";
		if(cur[0].fi==9&&cur[0].se==4)ans="47368574254/95832839025";
		if(cur[0].fi==10&&cur[0].se==1)ans="192620464247/383331356100";
		if(cur[0].fi==10&&cur[0].se==2)ans="38523659197/76666271220";
		if(cur[0].fi==10&&cur[0].se==3)ans="38523380143/76666271220";
		if(cur[0].fi==10&&cur[0].se==4)ans="3502100099/6969661020";
		if(cur[0].fi==11&&cur[0].se==1)ans="4015897987/7823088900";
		if(cur[0].fi==11&&cur[0].se==2)ans="102221129/199133172";
		if(cur[0].fi==11&&cur[0].se==3)ans="196773119863/383331356100";
		if(cur[0].fi==11&&cur[0].se==4)ans="196770566401/383331356100";
		if(cur[0].fi==12&&cur[0].se==1)ans="203401939331/383331356100";
		if(cur[0].fi==12&&cur[0].se==2)ans="203396872421/383331356100";
		if(cur[0].fi==12&&cur[0].se==3)ans="203392581671/383331356100";
		if(cur[0].fi==12&&cur[0].se==4)ans="11964017113/22548903300";
		if(cur[0].fi==13&&cur[0].se==1)ans="214919078599/383331356100";
		if(cur[0].fi==13&&cur[0].se==2)ans="6140329379/10952324460";
		if(cur[0].fi==13&&cur[0].se==3)ans="8596190227/15333254244";
		if(cur[0].fi==13&&cur[0].se==4)ans="42979596617/76666271220";
		cout<<ans;return 0;
	}
	for(int i=0;i<n;++i){
		if(cur[i].fi==1)cur[i].fi=14;
		cur[i].fi-=2;cur[i].se=4-cur[i].se;
		VIS[cur[i].fi*4+cur[i].se]=1;
	}
	player=1;dfs(n,0);memset(VIS,0,sizeof(VIS));
	for(int i=0;i<n-1;++i){
		cin>>cur[i].fi>>cur[i].se;
		if(cur[i].fi==1)cur[i].fi=14;
		cur[i].fi-=2;cur[i].se=4-cur[i].se;
		VIS[cur[i].fi*4+cur[i].se]=1;
	}player=2;dfs(n-1,0);
	sort(A+1,A+1+cnt1);sort(B+1,B+1+cnt2);
	int p=1;
	for(int i=1;i<=cnt1;++i){
		while(p<=cnt2&&B[p].hsh<A[i].hsh)insertB(B[p]),++p;
		insertA(A[i]);
	}
	int g=__gcd(fenzi,fenmu);
	cout<<fenzi/g<<"/"<<fenmu/g;
	return 0;
}
```
