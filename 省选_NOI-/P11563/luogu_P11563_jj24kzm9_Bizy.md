## 前言
这题真的好难，题面忒难读了。  
不过整体题目质量很高，而且解题思路也很巧妙。  
（我最后实在想不到二元环的容斥了，**菜**）  
## 正片
[传送门](https://www.luogu.com.cn/problem/P11563)    
题意是让我们在由 $p$ 数组组成的无向图里，给所有包含的边定向，将所有单独链多个或单个接成环的方案数。   
看到这道题，感觉一点思路没有，但是我们可以观察性质，注意到如果我们的无向图有点的度大于 3 ，那么这个图一定无法转换为 $a$ 能够构成的图，因为 $a$ 构成的图中每一个点有且只有一个入度和一个出度，所以这种情况直接无解判掉。  
所以除此以外，还能怎么样呢：  
![](https://cdn.luogu.com.cn/upload/image_hosting/agsoru1t.png)  

大致会出现以上三种情况。  

进行分讨  
1. 环：环可以自由选择方向，所以共有 $2^k$ 种，其中 $k$ 表示环的数量，由于环不可能在与链接起，所以是单独的，乘法原理。（特殊判断自环，因为自环两种方案一样）  
2. 链：令链的数量为 $x$ ，首先在链的内部自由定向，所以有 $2^x$ ，然后任选数量的环链起来，共记 $x!$ 种方案，所以共计 $2^x \times x!$ 种方案。  
然后你就会发现样例一都过不去，为什么，因为可能存在二元环，你可以发现二元环自己和自己链接是，不管怎么定向，方案其实是没变的，但在第二种情况中算了，所以需要去重。  
3. 二元环：我本来想的是将包含一个二元环的直接减去，但这其实是错的，我们可能会减重，观察：  
我们可以发现要求的答案其实是**恰好**算多了 0 次二元环自接，这引导我们想到二项式反演。  
令 $g_i$ 表示钦定 $i$ 个二元环算重，令 $y$ 表示二元环的数量,带二项式反演公式得：  
$ans = \sum_{i=0}^y \left( -1 \right)^i \times g_i$  
其中，$g_i = \binom{y}{i} \times \left( x-i \right)! \times 2^{x-i}$  
于是我们求出了链对于答案的贡献，最后在乘上环对于答案的贡献就做完了。
## code
```cpp
#include<bits/stdc++.h>
#define ll long long 
using namespace std;
inline ll read(){
	ll x=0,f=1;char ch=getchar();
	while(ch<'0'||ch>'9'){if(ch=='-'){f=-1;}ch=getchar();}
	while(ch>='0'&&ch<='9'){x=x*10+ch-'0';ch=getchar();}
	return x*f;
}
inline void write(ll x){ 
	if(x<0){putchar('-');x=-x;}
	if(x>=10)write(x/10);
	putchar(x%10+'0');
}
const ll mod=998244353;
const ll N=1e6+5;
ll n,jc[N],inv[N],sl1,sl2,sl3,tot,head[N],vis[N],pd,sum[N],d[N],fh[N];//sl1:链的数量 sl2:二元环的数量 sl3:环的数量
map<pair<int,int>,bool> mp;
int p[N];
ll ksm(ll a,ll b){
	ll ans=1,c=a;
	while(b){
		if(b&1){ans*=c;ans%=mod;}
		b/=2;c*=c;c%=mod;
	}
	return ans;
}
ll C(ll a,ll b){
	if(a<0||b<0||b>a)return 0;
	return jc[a]*inv[b]%mod*inv[a-b]%mod;
}
struct node{
	int v,nex;
}e[N*2];
void add(ll u,ll v){
	tot++;e[tot].v=v;e[tot].nex=head[u];head[u]=tot;
}
void dfs(ll u,ll fa){
	vis[u]=1;
	for(int i=head[u];i;i=e[i].nex){
		int v=e[i].v;
		if(v==fa||vis[v])continue;
		dfs(v,u);
	}
}
void dfs1(ll u,ll fa,ll &ans){
	vis[u]=1;
	ans++;
	for(int i=head[u];i;i=e[i].nex){
		int v=e[i].v;
		if(v==fa||vis[v])continue;
		dfs1(v,u,ans);
	}
}
//ture:是环 false:是链
ll F(ll a){
	return C(sl2,a)*ksm(2,sl1-a)%mod*jc[sl1-a]%mod;
}
signed main(){
	n=read();
	for(int i=1;i<=n;i++){
		p[i]=read();
		if(p[i]==i){
			d[i]+=2;
			vis[i]=1;
			continue;
		}
		if(p[p[i]]==i)continue;
		d[i]++;d[p[i]]++;
		add(i,p[i]);add(p[i],i);
	}
	for(int i=1;i<=n;i++){
		if(d[i]>=3){
			cout<<0<<'\n';
			return 0;
		}
	}
	jc[0]=1;for(int i=1;i<N;i++)jc[i]=jc[i-1]*i%mod;
	inv[N-1]=ksm(jc[N-1],mod-2);
	for(int i=N-2;i>=0;i--)inv[i]=inv[i+1]*(i+1)%mod;
//	for(int i=1;i<=n;i++){
//		cout<<i<<" "<<d[i]<<'\n';
//	}
	for(int i=1;i<=n;i++){
		if(vis[i]==0&&d[i]==1){
			sl1++;
			ll len=0;
			dfs1(i,0,len);
			if(len==2)sl2++;
		}
	}
	for(int i=1;i<=n;i++)
		if(!vis[i])
			dfs(i,0),sl3++;
//	cout<<sl1<<" "<<sl2<<" "<<sl3<<'\n';
	ll ans=1,cs=0;
	ans=ksm(2,sl3);
	for(int i=0;i<=sl2;i++){
		cs+=ksm(-1,i)*F(i)%mod;
		cs%=mod;
	}
	cout<<(ans*cs%mod+mod)%mod;
	return 0;
}
```
