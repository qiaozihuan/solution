其实没那么复杂啦，我们可以来优化暴力。

先转换成合法方案数，然后直接设状态求这个东西。

下文描述几个祖先的权值，存储方式均为**最深的在个位**，次深的在十位，以此类推。

## 第一步：$10^5n$

$f_{i,w}$ 代表点 $i$ 往上**四个祖先**的权值为 $w$ 时合法方案数。

转移直接枚举 $i$ 的权值，判断合不合法就可以了。

状态数 $10^4n$，转移 $10$，所以复杂度是 $10^5n$ 的。

但是 $2\times 10^9$ 不像是能跑过去，而且空间也会炸。

## 第二步：$10^4n$

写一下转移式子：

- $b_{i,w}$ 代表点 $i$ 往上**五个祖先**的权值为 $w$ 是否合法。$i$ 是 $t$ 的儿子。
- $f_{t,10^3x+y}=\sum\limits_{z=0}^{9} \left( [b_{t,10^4x+10y+z}]\cdot \prod\limits_i f_{i,10y+z} \right)$。

容易发现最高位 $x$ 的值只和判合法有关系。

所以再设 $g_{i,w}$ 代表点 $i$ 往上**三个祖先**的权值为 $w$ 时合法方案数，**不考虑 $i$ 处的限制**。

$f_{i,w}$ 依然保留，但是只记录**设置 $i$ 的点权后可能不满足某个条件**的状态。

状态数变为 $10^3n+m$，加上转移，得到了 $10^4n+10m$ 的做法。

$2\times 10^8$ 看起来能跑，然而我没卡过去。

::::info[带少量注释的该步代码]
```cpp
//题解的 f 用 h 表示，g 用 f 表示，注意鉴别 
#include<bits/stdc++.h>
#define MX 20005
#define LL long long
//b[t][w]判断这个是否是另用f存的状态 
#define get(t,w) ((!b[(t)][(w)])?(f[(t)][(w)%hi]):(h[(t)][(w)]))
using namespace std;
const int mod=1234567,hi=1000;int read();
unordered_map<int,int> mp[MX],h[MX];
bitset<10000> b[MX];
int n,m,fa[MX],f[MX][1000],g[1000][10];
vector<int> v[MX],cl[MX];
void solve(int t){
	for(auto i:v[t]){solve(i);}
	//计算 g[t][w] 
	for(int i=0;i<hi;i++){
		int tot=0;
		for(int w=0;w<10;w++){
			LL mul=1;
			for(auto j:v[t])
				mul=mul*get(j,i*10+w)%mod;
			g[i][w]=mul,tot+=mul;
			//这里存g[i][w]是防止计算f假掉的
			//不然来一个菊花可以卡到10nm 
		}f[t][i]=tot%mod;
	}
	//计算 f[t][w] 
	for(auto W:cl[t]){
		int i=W%hi,tot=0;
		for(int w=0;w<10;w++){
			if(!mp[t].count(W*10+w)) tot+=g[i][w];}
		h[t][W]=tot%mod;
	}
}
signed main(){
	n=read();m=read();
	for(int i=1;i<n;i++){
		fa[i]=read();
		v[fa[i]].emplace_back(i);
	}
	for(int i=1;i<=m;i++){
		int x=read();int y=read();
		//注意本题解的权值记录方式和输入个数不同，所以要翻转 
		int z=(y/10000)+((y/1000)%10)*10+((y/100)%10)*100+((y/10)%10)*1000+(y%10)*10000;
		mp[x][z]=1;
	}m=0;
	for(int i=1;i<=n;i++){
		for(auto I:mp[i]){
			int x=I.first,y=I.second;
			//这里进行了一个判重 
			if(!y){continue;}b[i][x/10]=1;
			cl[i].emplace_back(x/10);
		}
	} 
	solve(0);
	int tot=1;for(int i=0;i<n;i++) tot=tot*10%mod;
	int res=(tot+mod-f[0][0])%mod;//总方案-合法方案 
	printf("%d\n",res);
	return 0;
}
int read(){
	int Ca=0;char Cr=' ';int Cf=1;
	while(Cr<'0' || Cr>'9'){Cr=getchar();if(Cr=='-'){Cf=-1;}}
	while(Cr>='0' && Cr<='9'){Ca=Ca*10+Cr-48;Cr=getchar();}
	return Ca*Cf;
}
```

::::

## 第三步：$10^3n+10m$

$f_{i,w}$ 因为只有 $m$ 个状态转移的复杂度就是对的，不用优化。

考虑优化 $g_{i,w}$ 的转移。

我们发现大部分情况下，$g_{t,10^2x+y}=\sum\limits_{z=0}^{9} \cdot \prod\limits_i g_{i,10y+z}$。

这个转移和 $x$ 无关。所以只要对 $10^2$ 个状态进行转移，其他状态复制过去就可以。

少数情况下，$i$ 可能取的是 $f_{i,w}$ 而不是 $g_{i,w}$。

这个少数情况数也是 $O(m)$ 的，只要对这些情况重新算一遍就可以了。

注意这里因为关联到度数只能乘逆元，就有两个小问题：
- 有可能取模后值为 $0$，需要特判。
- $1234567=127\times 9721$，为了保证逆元存在需要对两个模数分别求一遍拼起来。

预处理逆元，这里模数变得很小所以直接求。

复杂度就来到了 $10^3n+10m$，$2\times 10^7$ 随便跑。

注意到这个东西几乎不关于 $m$，可以大胆将 $m$ 开到 $10^6$。

::::info[带少量注释的最终代码]
```cpp
//题解的 f 用 h 表示，g 用 f 表示，注意鉴别 
//g[w][x] 表示 f[w] 下点 i 赋权值 x 得到的乘积
//g0[w][x] 表示这个乘积里面 0 的个数，上面只计算非 0
//G和G0同理 
#include<bits/stdc++.h>
#define MX 20005
using namespace std;
const int MOD=1234567;int read();
unordered_map<int,int> mp[MX],h[MX];
int n,m,e[MX],fa[MX],f[MX][1000];
int g[1000][10],g0[1000][10],G[100][10],G0[100][10];
vector<int> v[MX],cl[MX];int ny[MX];
int qpow(int x,int mod){
	int z=1,y=mod-2;while(y){
		if(y&1) z=z*x%mod;
		x=x*x%mod,y>>=1;
	}return z;
}
void solve(int t,int mod){
	for(auto i:v[t]){solve(i,mod);}
	m=0;for(auto i:v[t]){e[++m]=i;}
	//计算 g[t][w] 
	for(int i=0;i<1000;i++){
		if(i>=100){f[t][i]=f[t][i-100];continue;}
		int tot=0,fr=i*10;
		for(int w=0;w<10;w++){
			int mul=1;G0[i][w]=0;
			for(int J=1,j=e[1];J<=m;j=e[++J]){
				if(f[j][fr]) mul=mul*f[j][fr]%mod;
				else G0[i][w]++;
			}G[i][w]=mul,tot+=mul*(!G0[i][w]),fr++;
		}f[t][i]=tot%mod;
	}
	for(auto j:v[t]){
		for(auto W:cl[j]){
			int i=W/10,w=W%10;
			//“特殊情况”，更新一遍答案 
			if(g[i][w]<0){g[i][w]=G[i%100][w],g0[i][w]=G0[i%100][w];}
			f[t][i]=(f[t][i]+mod-g[i][w]*(!g0[i][w]))%mod;
			if(f[j][W%1000]) g[i][w]=g[i][w]*ny[f[j][W%1000]]%mod; else g0[i][w]--;
			g[i][w]=g[i][w]*h[j][W]%mod;
			f[t][i]=(f[t][i]+g[i][w]*(!g0[i][w]))%mod;
		}
	}
	//计算 f[t][w] 
	for(auto W:cl[t]){
		int i=W%1000,tot=0;
		for(int w=0;w<10;w++) if(!mp[t].count(W*10+w))
			tot+=((g[i][w]>=0)?(g[i][w]*(!g0[i][w])):(G[i%100][w]*(!G0[i%100][w])));
		h[t][W]=tot%mod;
	}
	for(auto j:v[t]){for(auto W:cl[j]){
		g[W/10][W%10]=-1;}}
}
signed main(){
	n=read();m=read();
	for(int i=1;i<n;i++){
		fa[i]=read();
		v[fa[i]].emplace_back(i);
	}
	for(int i=1;i<=m;i++){
		int x=read();int y=read();
		//注意本题解的权值记录方式和输入个数不同，所以要翻转 
		int z=(y/10000)+((y/1000)%10)*10+((y/100)%10)*100+((y/10)%10)*1000+(y%10)*10000;
		mp[x][z]=h[x][z/10]=1;
	}m=0;
	for(int i=1;i<=n;i++){for(auto I:h[i]){
		cl[i].emplace_back(I.first);}}//这里进行了一个判重 
	memset(g,-1,sizeof(g));
	//两个模数分别算一遍 
	for(int i=1;i<127;i++) ny[i]=qpow(i,127);
	solve(0,127);int resa=f[0][0];
	for(int i=1;i<9721;i++) ny[i]=qpow(i,9721);
	solve(0,9721);int resb=f[0][0];
	int tot=1;for(int i=0;i<n;i++) tot=tot*10%MOD;
	//把两个答案拼起来 
	int res=0;for(int i=0;i<MOD;i++) if(i%127==resa && i%9721==resb) res=i;
	int oup=(tot+MOD-res)%MOD;
	printf("%d\n",oup);
	return 0;
}
int read(){
	int Ca=0;char Cr=' ';int Cf=1;
	while(Cr<'0' || Cr>'9'){Cr=getchar();if(Cr=='-'){Cf=-1;}}
	while(Cr>='0' && Cr<='9'){Ca=Ca*10+Cr-48;Cr=getchar();}
	return Ca*Cf;
}
```

::::
