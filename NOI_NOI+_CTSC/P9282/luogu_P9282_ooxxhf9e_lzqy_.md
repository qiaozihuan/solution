不会 PAM 不会 manacher 不会回文树啥都不会。

首先一个结论是本质不同的回文串只有 $O(n)$ 个，考虑二分每个中心点的极长回文串长度 $len$，此时新增的回文串一定是 $len$ 的一段后缀，是否出现过就用 map 存哈希值即可。

把 $O(n)$ 个回文串拿出来之后的 DP 是容易的，每次折半然后查询一半的哈希值对应的回文串的 $f$ 值即可，这一部分可以在找回文串的 map 上操作。

最后一个问题是查找每个回文串在原串中出现的次数。

容易发现回文会构成一个森林。具体地，$S$ 向 $cSc$ 连边，其中 $c$ 是一个字符。那么对于每一个中心，其贡献的回文串一定是一条到根的链，差分之后累加子树和即可。

时间复杂度 $O(n\log^2n)$。

```cpp
#include<bits/stdc++.h>
#define mp make_pair
#define il inline
using namespace std;
const int maxn=300010;
const int mod1=998244353; 
const int mod2=1e9+7;
const int base1=37;
const int base2=39;
char c[maxn];
int h11[maxn],h21[maxn],p1[maxn];
int h12[maxn],h22[maxn],p2[maxn];
int ans[maxn],n,m;
void init(){
	p1[0]=1;
	for(int i=1;i<=n;i++)
		p1[i]=1ll*p1[i-1]*base1%mod1;
	for(int i=1;i<=n;i++)
		h11[i]=(1ll*h11[i-1]*base1+c[i])%mod1;
	for(int i=n;i;i--)
		h21[i]=(1ll*h21[i+1]*base1+c[i])%mod1;
	p2[0]=1;
	for(int i=1;i<=n;i++)
		p2[i]=1ll*p2[i-1]*base2%mod2;
	for(int i=1;i<=n;i++)
		h12[i]=(1ll*h12[i-1]*base2+c[i])%mod2;
	for(int i=n;i;i--)
		h22[i]=(1ll*h22[i+1]*base2+c[i])%mod2;
}
pair<int,int> H1(int l,int r){
	return mp((h11[r]-1ll*h11[l-1]*p1[r-l+1]%mod1+mod1)%mod1,
			   (h12[r]-1ll*h12[l-1]*p2[r-l+1]%mod2+mod2)%mod2);
}
pair<int,int> H2(int l,int r){
	return mp((h21[l]-1ll*h21[r+1]*p1[r-l+1]%mod1+mod1)%mod1,
			   (h22[l]-1ll*h22[r+1]*p2[r-l+1]%mod2+mod2)%mod2);
}
struct info{
	int l,r,id;
	info(int a=0,int b=0,int c=0){l=a,r=b,id=c;}
}a[maxn];
bool cmp(info a,info b){return a.r-a.l+1<b.r-b.l+1;}
map<pair<int,int>,int>id;
int f[maxn],tag[maxn],N;
struct edge{
	int v,to;
}e[maxn<<1];
int head[maxn],ecnt;
void addedge(int u,int v){
	e[++ecnt].v=v,e[ecnt].to=head[u],head[u]=ecnt;
}
int loc[maxn];
int L2[maxn],R2[maxn];
int L1[maxn],R1[maxn],fa[maxn];
void dfs(int x){
	for(int i=head[x];i;i=e[i].to) 
		dfs(e[i].v),tag[x]+=tag[e[i].v];
}
void calc(){
	for(int i=1;i<=n;i++){
		int l=0,r=min(i-1,n-i),mid;
		while(r>l){
			mid=l+r+1>>1;
			if(H1(i-mid,i+mid)==H2(i-mid,i+mid)) l=mid;
			else r=mid-1;
		}L1[i]=i-l,R1[i]=i+l;
		for(int j=l;~j;j--){
			if(id[H1(i-j,i+j)]) break;
			id[H1(i-j,i+j)]=++N;
			a[N]=info(i-j,i+j,N);
		}
	}
	for(int i=1;i<n;i++){
		if(c[i]!=c[i+1]) continue;
		int l=1,r=min(i,n-i),mid;
		while(r>l){
			mid=l+r+1>>1;
			if(H1(i-mid+1,i+mid)==H2(i-mid+1,i+mid)) l=mid;
			else r=mid-1;
		}L2[i]=i-l+1,R2[i]=i+l;
		for(int j=l;j;j--){
			if(id[H1(i-j+1,i+j)]) break;
			id[H1(i-j+1,i+j)]=++N;
			a[N]=info(i-j+1,i+j,N);
		}
	}
	sort(a+1,a+1+N,cmp);
	for(int i=1;i<=N;i++) loc[a[i].id]=i;
	for(int i=1,j;i<=N;i++)
		if(a[i].r==a[i].l) f[i]=1;
		else if(j=id[H1(a[i].l,(a[i].l+a[i].r)/2)]) f[i]=f[loc[j]]+1;
		else f[i]=1;
	for(int i=1,j;i<=N;i++)
		if(a[i].r-a[i].l<2) continue;
		else if(j=id[H1(a[i].l+1,a[i].r-1)]) addedge(loc[j],i),fa[i]=loc[j];
	for(int i=1;i<=n;i++) tag[loc[id[H1(L1[i],R1[i])]]]++;
	for(int i=1;i<n;i++) if(L2[i]) tag[loc[id[H1(L2[i],R2[i])]]]++;
	for(int i=1;i<=N;i++)
		if(!fa[i]) dfs(i);
	for(int i=1;i<=N;i++)
		ans[f[i]]+=tag[i];
}
int main(){
	scanf("%d%d",&n,&m);
	scanf("%s",c+1);
	init(),calc();
	for(int i=1;i<=m;i++)
		printf("%d ",ans[i]);
	printf("\n");
	return 0;
}
```
