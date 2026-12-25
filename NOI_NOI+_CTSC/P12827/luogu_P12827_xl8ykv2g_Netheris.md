线性基板子。

两个询问都是要选出偶数个数。考虑转化形式，最平常的就是直接进行差分，设 $b_i=a_i \oplus a_{i+1}$，那么原本在 $a$ 的区间 $[l,r]$ 内选偶数个数就转化为在 $b$ 的区间 $[l,r-1]$ 内选任意个数。

那么现在这个问题就被简化为线性基最普通的形式了。

类型 $1$ 的询问比较简单，直接求最大值。

对于类型 $0$ 的询问，我们考虑一位一位去考虑。

具体的，我们从高位到低位扫线性基，设当前扫到第 $i$ 位，那么如果 $x$ 的第 $i$ 位是 $1$，我们可以计算这一位为 $0$ 的时候的答案，然后继续扫，以计算这一位为 $1$ 的答案。设线性基后面的位中有 $cnt$ 个数，根据线性基构造的唯一性，这一位为 $0$ 对答案的贡献就是 $2^{cnt}$。

但这只是线性基内对答案的贡献，我们还要考虑线性基之外的。设有 $tot$ 个数不在线性基中，那么将答案乘上 $2^{tot}$ 即可。

区间询问，写个猫树分治即可。

时间复杂度 $O(n\log n\log V)$，时间戳线性基能单 $\log$。

```cpp
#include<bits/stdc++.h>
using namespace std;
inline int read(){
	int x=0;bool f=0;char ch=getchar();
	while(ch<'0'||ch>'9')f^=(ch=='-'),ch=getchar();
	while('0'<=ch&&ch<='9')x=(x<<1)+(x<<3)+(ch^48),ch=getchar();
	return f?-x:x;
}
const int Maxn=5e5+5,mod=1e9+7;
int n,q;
int a[Maxn];
int ans[Maxn];
struct Query{
	int op,l,r,x,id;
};
int pw[Maxn];
struct XOR{
	int f[31]={0},cnt=0;
	inline void clear(){
		cnt=0;
		for(int i=0;i<=30;i++)f[i]=0;
	}
	inline void insert(int x){
		for(int i=29;~i;i--)
			if((x>>i)&1){
				if(!f[i]){f[i]=x;cnt++;return;}
				x^=f[i];
			}
	}
	inline int query(int x){
		for(int i=29;~i;i--)x=max(x,x^f[i]);
		return x;
	}
	inline int sol(int len,int x){
		int now=0,del=0,ans=0;
		for(int i=29;~i;i--){
			del+=(f[i]>0);
			if((x>>i)&1){
				if(((now>>i)&1)&&f[i]){
					ans=(ans+pw[cnt-del])%mod;
				}
				if(!((now>>i)&1)){
					ans=(ans+pw[cnt-del])%mod;
					if(!f[i])break;
					now^=f[i];
				}
			}else{
				if((now>>i)&1){
					if(!f[i])break;
					now^=f[i];
				}
			}
			if(i==0)ans=(ans+1)%mod;
		}
		return 1ll*ans*pw[len-cnt]%mod;
	}
}pre[Maxn],suf[Maxn];
inline XOR merge(XOR a,XOR b){
	for(int i=0;i<30;i++)if(b.f[i])a.insert(b.f[i]);
	return a;
}

void solve(int l,int r,vector<Query>Q){
	if(Q.empty())return;
	if(l==r){
		XOR h;h.clear();h.insert(a[l]);
		for(Query it:Q){
			if(it.op==0)ans[it.id]=h.sol(1,it.x);
			else ans[it.id]=h.query(it.x);
		}
		return;
	}
	int mid=l+r>>1;
	vector<Query>Ql,Qr;pre[mid+1].clear();
	for(int i=mid;i>=l;i--)pre[i].clear(),pre[i]=pre[i+1],pre[i].insert(a[i]);
	suf[mid].clear();
	for(int i=mid+1;i<=r;i++)suf[i].clear(),suf[i]=suf[i-1],suf[i].insert(a[i]);
	XOR h;
	for(Query it:Q){
		if(it.r<=mid)Ql.push_back(it);
		else if(it.l>mid)Qr.push_back(it);
		else{
			h.clear();h=merge(pre[it.l],suf[it.r]);
			if(it.op==0)ans[it.id]=h.sol(it.r-it.l+1,it.x);
			else ans[it.id]=h.query(it.x);
		}
	}
	
	solve(l,mid,Ql);solve(mid+1,r,Qr);
}

inline void Main(){
	n=read();q=read();
	for(int i=1;i<=n;i++)a[i]=read();
	for(int i=1;i<n;i++)a[i]=(a[i]^a[i+1]);
	vector<Query>b;
	for(int i=1;i<=q;i++){
		b.push_back({read(),read(),read()-1,read(),i});
	}
	solve(1,n-1,b);
	for(int i=1;i<=q;i++)printf("%d\n",ans[i]);
}
signed main(){
	int T=read();
	pw[0]=1;for(int i=1;i<=5e5;i++)pw[i]=(pw[i-1]+pw[i-1])%mod;
	while(T--)Main();
	return 0;
}


```
