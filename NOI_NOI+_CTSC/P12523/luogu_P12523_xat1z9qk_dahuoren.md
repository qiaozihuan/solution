本题首先有一个比较厉害的转化。

注意到将操作 $x\rightarrow x^2+2x$ 左右同时加一，就变为完全平方公式 $x+1\rightarrow (x+1)^2$，于是考虑用 $a_i+1$ 的值代替 $a_i$。

又由于答案的方案数是 $\prod (a_i+1)-1$，因此我们只需存储 $a_i+1$ 的值，每次操作本质是将 $a_i+1$ 变为 $(a_i+1)^{2^k}$，即区间乘方。

用线段树去维护区间乘方和区间乘积，直接做是 $O(n\log n\log p)$ 的，会被卡飞，考虑优化。

事实上，可以用原根，将序列中的数转化为同底数的不同幂次，因为 $g^x$ 在 $0\leq x<\varphi(p)$ 时恰好遍历整个既约剩余系。

于是我们要干 $n$ 次转化，每次相当于是解 $a_i+1\equiv g^x(\bmod p)$ 这样一个同余方程。这里有两种方法。

第一个是用 BSGS 可以做到 $O(B)$ 预处理后单次 $O(\frac pB)$ 求解。总复杂度为 $O(B+\frac {np}{B})$，取 $B=\sqrt {np}$ 时有最优复杂度 $O(\sqrt {np})$。但是你需要手写哈希表，使用 gp_hash_table 会 MLE，使用 map, umap 会 T 飞（或许是我的实现太劣了 qwq）。

第二个是使用[基于值域预处理的快速离散对数](https://www.luogu.com.cn/problem/P11175)，在 $O(\frac {p^{0.75}}{\log^{0.5} p})$ 的复杂度内预处理，$O(n\log n)$ 复杂度查询。这个就非常可过了。

于是我们此时将序列中的数转化为同底数 $g$ 的不同幂次。此时的操作就相当于将幂次做区间乘法，查询相当于对区间的幂次求和后做快速幂，答案即为 $g^{\sum x_i}-1$。

此时再用线段树去求解，就是简单的区间乘法 + 区间求和，复杂度降至 $O((n+q)\log n)$。然后就做完了。

注意 $10^9+7$ 的最小原根为 $5$，可以直接用。

参考代码使用**基于值域预处理的快速离散对数**求解。

```cpp
#include<bits/stdc++.h>
#include<ext/pb_ds/assoc_container.hpp>
#include<ext/pb_ds/hash_policy.hpp>
#define int long long
using namespace std;
using namespace __gnu_pbds;
int read(){
	char c=getchar();int f=0,fu=1;
	while(c!='-'&&(c<'0'||c>'9'))c=getchar();
	if(c=='-')fu=-1,c=getchar();
	while(c>='0'&&c<='9')f=f*10+c-'0',c=getchar();
	return f*fu;
}
void output(int x){
	if(x<0)putchar('-'),x=-x;
	if(x>9)output(x/10);
	putchar(x%10+'0');
}
const int MOD = 1e9+7;
const int INF = 1e18;
const int N = 1e6+5;
const int MOD2 = 1e9+6;
const int M = 31700;
int n,q,typ,B,lim,a[N],pri[M],lg[M],cnt,log0,bb;
bool vis[M];
gp_hash_table<int32_t,int32_t> mp;
int ksm(int x,int p,int mod){
	if(!p)return 1;
	int f=ksm(x,p>>1,mod);
	f=f*f%mod;
	if(p&1)f=f*x%mod;
	return f;
}
void prep(){
	B=sqrt(MOD*sqrt(MOD)/log(MOD));
	lim=(MOD+B-1)/B;
	int nw=1;
	for(int i = 0;i<=B;++i){
		mp[nw]=i+1,nw=nw*5%MOD;
	}
}
int BSGS(int b){
	int ans=INF,inv=ksm(b,MOD-2,MOD),ad=ksm(5,B,MOD),num=ad*inv%MOD;
	for(int i = 1;i<=lim;++i){
		if(mp.find(num)!=mp.end())return i*B-mp[num]+1;
		num=num*ad%MOD;
	}
	if(ans==INF)return -1;
	return ans;
}
int query(int y){
	if(y<=bb)return lg[y];
	int v=MOD/y,r=MOD%y;
	if(r<y-r)return (log0+query(r)-lg[v]+MOD-1)%(MOD-1);
	return (query(y-r)-lg[v+1]+MOD-1)%(MOD-1);
}
struct segmenttree{
	int t[N<<2],tag[N<<2];
	void bdtree(int nowl,int nowr,int nowp){
		if(nowl==nowr){
			t[nowp]=a[nowl],tag[nowp]=1;
			return ;
		}
		int mid=(nowl+nowr)>>1;
		bdtree(nowl,mid,nowp<<1);
		bdtree(mid+1,nowr,nowp<<1|1);
		t[nowp]=(t[nowp<<1]+t[nowp<<1|1])%MOD2,tag[nowp]=1;
	}
	void pushdown(int nowp){
		if(tag[nowp]==1)return ;
		(t[nowp<<1]*=tag[nowp])%=MOD2,(t[nowp<<1|1]*=tag[nowp])%=MOD2;
		(tag[nowp<<1]*=tag[nowp])%=MOD2,(tag[nowp<<1|1]*=tag[nowp])%=MOD2;
		tag[nowp]=1;
	}
	void update(int rl,int rr,int dt,int nowl,int nowr,int nowp){
		if(rl<=nowl&&nowr<=rr){
			t[nowp]=t[nowp]*dt%MOD2,tag[nowp]=tag[nowp]*dt%MOD2;
			return ;
		}
		int mid=(nowl+nowr)>>1;
		pushdown(nowp);
		if(rl<=mid)update(rl,rr,dt,nowl,mid,nowp<<1);
		if(rr>mid)update(rl,rr,dt,mid+1,nowr,nowp<<1|1);
		t[nowp]=(t[nowp<<1]+t[nowp<<1|1])%MOD2;
	}
	int query(int rl,int rr,int nowl,int nowr,int nowp){
		if(rl<=nowl&&nowr<=rr)return t[nowp];
		int mid=(nowl+nowr)>>1,js=0;
		pushdown(nowp);
		if(rl<=mid)js+=query(rl,rr,nowl,mid,nowp<<1);
		if(rr>mid)js+=query(rl,rr,mid+1,nowr,nowp<<1|1);
		return js%MOD2;
	}
} t;
int lstans;
signed main(){
	n=read(),q=read(),typ=read();
	prep();
	log0=BSGS(MOD-1),bb=ceil(sqrt(MOD))+1;
	for(int i = 2;i<=bb;++i){
		if(!vis[i])pri[++cnt]=i,lg[i]=BSGS(i);
		for(int j = 1;j<=cnt&&i*pri[j]<=bb;++j){
			vis[i*pri[j]]=1;
			lg[i*pri[j]]=(lg[i]+lg[pri[j]])%(MOD-1);
			if(i%pri[j])break;
		}
	}
	for(int i = 1;i<=n;++i){
		a[i]=read();
		a[i]=query(a[i]+1);
	}
	t.bdtree(1,n,1);
	int op,l,r,k,ans;
	while(q--){
		op=read();
		if(op==1){
			l=read(),r=read(),k=read();
			t.update(l,r,ksm(2,k,MOD2),1,n,1);
		}else{
			l=read(),r=read();
			ans=t.query(l,r,1,n,1);
			ans=(ksm(5,ans,MOD)+MOD-1)%MOD;
			if(typ==0){
				output(ans);putchar('\n');
			}else lstans^=ans;
		}
	}
	if(typ==1)output(lstans);
    return 0;
}
```
