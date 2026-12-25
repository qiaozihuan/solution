思路比较显然，分块。

对于每个 $\gcd(x,a_x)$ 最多变化 $x$ 分解质因数的每个质数的指数和，比 $O(\log n)$ 小一点，我们就当它是 $O(\log n)$ 算。

每一次修改 $\gcd(x,a_x)$，就对 $x$ 所在的块暴力重构，每一个数最多被改 $O(\log n)$ 次，每次重构是 $O(\sqrt{n})$ 的，所以时间复杂度可以做到 $O(n\sqrt{n}\log n)$，改一下块长可以做到 $O(n\sqrt{n\log n})$。

对于每一个 $x$，存下 $\frac{x}{\gcd(x,a_x)}$ 含哪些质因数，每次修改的之后直接改即可，用 set 的时间复杂度是 $O(\log n)$，不过每次修改只用查乘上的数的质因数个数次，差不多是 $O(n\log^2 n)$。

~~不是最劣解。~~

```cpp
#include <bits/stdc++.h>
using namespace std;
const int N=2.5e5+5;
const int inf=2.5e5;
const int M=300;
const int mod=998244353;
int n,m,a[N],opt,l,r,c;
int id[N],nxt[N],jmp[N],del[N],flag[N];
int V,pos[N],L[N],R[N],sum[N],tag[N];
int prime[N],bac[N],tot=0,vis[N];
set<int>s[22100];
int gcd(int a,int b){
	if(!b)return a;
	return gcd(b,a%b);
}
void init(){
	V=(n-1)/M+1;
	for(int i=1;i<=V;i++)L[i]=R[i-1]+1,R[i]=i*M;
	R[V]=n;
	for(int i=1;i<=V;i++){
		tag[i]=1;
		for(int j=L[i];j<=R[i];j++)pos[j]=i;
	}
	for(int i=2;i<=inf;i++){
		if(!vis[i])prime[++tot]=i,bac[i]=tot;
		for(int j=1;j<=tot&&i*prime[j]<=inf;j++){
			vis[i*prime[j]]=1;
			if(i%prime[j]==0)break;
		}
	}
}
void build(int i){
	for(int j=R[i];j>=L[i];j--){
		sum[j]=a[j];
		jmp[j]=nxt[j]+j;
		if(jmp[j]<=R[i])sum[j]+=sum[jmp[j]],jmp[j]=jmp[jmp[j]];
		sum[j]%=mod;
	}
}
void upd(int l,int r,int c){
	for(int i=l;i<=r;i++){
		a[i]=1ll*a[i]*c%mod;
		nxt[i]*=gcd(id[i],c);
		id[i]/=gcd(id[i],c);
	}
}
void calc(int l,int r,int now,int p){
	if(s[bac[p]].empty())return;
	set<int>::iterator it=s[bac[p]].lower_bound(l);
	if(it==s[bac[p]].end())return;
	int top=0;
	while(it!=s[bac[p]].end()&&*it<=r){
		int t=*it;
		nxt[t]*=gcd(id[t],now);
		id[t]/=gcd(id[t],now);
		if(id[t]%p!=0)del[++top]=t;
		flag[pos[t]]=1;
		it++;
	}
	for(int i=1;i<=top;i++)s[bac[p]].erase(del[i]);
	for(int i=pos[l];i<=pos[r];i++){
		if(flag[i])build(i);
		flag[i]=0;
	}
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin >>n>>m;
	init();
	for(int i=1;i<=n;i++){
		cin >>a[i];
		nxt[i]=gcd(i,a[i]);
		c=id[i]=i/nxt[i];
		for(int j=1;prime[j]*prime[j]<=c;j++){
			if(c%prime[j]==0)s[j].insert(i);
			while(c%prime[j]==0)c/=prime[j];
		}
		if(c!=1)s[bac[c]].insert(i);
	}
	for(int i=1;i<=V;i++){
		build(i);
	}
	while(m--){
		cin >>opt;
		if(opt==1){
			cin >>l>>r>>c;
			if(pos[l]==pos[r])upd(l,r,c),build(pos[l]);
			else{
				upd(l,R[pos[l]],c),upd(L[pos[r]],r,c);
				build(pos[l]),build(pos[r]);
				if(pos[l]+1==pos[r])continue;
				for(int i=pos[l]+1;i<=pos[r]-1;i++)tag[i]=1ll*tag[i]*c%mod;
				for(int i=1;prime[i]*prime[i]<=c;i++){
					int now=1;
					while(c%prime[i]==0)now*=prime[i],c/=prime[i];
					if(now!=1)calc(R[pos[l]]+1,L[pos[r]]-1,now,prime[i]);
				}
				if(c!=1)calc(R[pos[l]]+1,L[pos[r]]-1,c,c);
			}
		}else{
			cin >>c;
			int ans=0;
			while(c<=n){
				ans=(ans+1ll*sum[c]*tag[pos[c]]%mod)%mod;
				c=jmp[c];
			}
			cout <<ans<<"\n";
		}
	}
	return 0;
}

```
