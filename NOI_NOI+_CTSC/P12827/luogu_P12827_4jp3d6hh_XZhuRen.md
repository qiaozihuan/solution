为运算用 $\oplus,\And,|$ 表示。

$\mathcal{O}(q\log^2n)$ 能冲过 qwq。

对于序列中的数 $a_i\to a_i\oplus 2^{30}$，一类询问 $x\to x\oplus 2^{30}$。

直接对原序列猫树分治，则我们做一个前缀线性基，另一边扫描，扫到的时候合并。

零类询问合并后暴力做求 $x$ 的 $rank$，注意要 $rank+1$ 后乘上 $0$ 个数。

一类询问合并后暴力求 $\max$。

没了，两个 $\log$ 即可冲过，注意零询问别写二分。

```cpp

#include<bits/stdc++.h>
using namespace std;
typedef long long ll1;
const int N=5e5+5;
const int M=1e6+5;
const int KK=30;
const ll1 mod=1e9+7;
const int SB=1<<30;
const int inf=INT_MAX;
int d[KK+1],cnt=0;
ll1 pow2[N];
struct xorbase{
	int b[KK+1],cnt0=0;
	void ins(int x){
		for(int k=KK;k>=0;k--){
			if(((x>>k)&1)){
				if(b[k])x^=b[k];
				else{b[k]=x;return;}
			}
		}
		cnt0++;
		return;
	}
	void rebuild(){
		cnt=0;
		for(int i=0;i<=KK;i++){
			for(int j=i-1;j>=0;j--)
				if(b[i]&(1ll<<j))b[i]^=b[j];
			if(b[i])d[cnt++]=b[i];
		}
	}
	int qk(int k){
		int ans=0;
		for(int i=0;i<cnt;i++)
			if((k>>i)&1)ans^=d[i];
		return ans;
	}
	int qrank(int x){
		rebuild();
		ll1 lt=1,rt=1ll<<cnt,md=0,ans=0;
		// while(lt<=rt){
		// 	md=(lt+rt)>>1;
		// 	if(qk(md)<=x)ans=md,lt=md+1;
		// 	else rt=md-1;
		// }
		int nw=0;
		for(int i=cnt-1;i>=0;i--){
			if((nw^(d[i]))<=x){
				nw^=d[i],ans|=(1ll<<i);
			}
			// if((k>>i)&1)ans^=d[i];
		}
		ans++;
		ans=ans%mod*pow2[cnt0]%mod;
		return ans;
	}
	int qmx(int x){
		int ans=x;
		for(int k=KK;k>=0;k--)
			if((ans^b[k])>ans)ans^=b[k];
		return ans;
	}
	void clear(){cnt0=0;memset(b,0,sizeof b);}
	void operator +=(const xorbase &o){
		cnt0+=o.cnt0;
		for(int k=KK;k>=0;k--)if(o.b[k])ins(o.b[k]);
	}
}bs[N],tbs,bs1;
int n,q,Ans[N],a[N];
struct qrys{
	int l,r,val,id;
	bool operator<(const qrys &o)const{return l>o.l;}
};vector<qrys>qs[M];
#define ls (o<<1)
#define rs (ls|1)
#define mid ((l+r)>>1)
void ins(int o,int l,int r,int lt,int rt,int x,int id){
	if(lt<=mid&&rt>mid||rt==mid||lt==mid+1){qs[o].emplace_back((qrys){lt,rt,x,id});return;}
	if(l!=r-1)
	rt<=mid?ins(ls,l,mid,lt,rt,x,id):ins(rs,mid,r,lt,rt,x,id);
}
void solve(int o,int l,int r){
	tbs.clear(),bs[mid].clear();
	for(int i=mid+1;i<=r;i++){
		bs[i]=bs[i-1],bs[i].ins(a[i]);
	}
	sort(qs[o].begin(),qs[o].end());
	int nw=0;
	for(int i=mid+1;i>=l;i--){
		if(i<=mid)tbs.ins(a[i]);
		while(nw<int(qs[o].size())){
			auto cq=qs[o][nw];
			if(cq.l==i){
				bs1=tbs;
				bs1+=bs[cq.r];
				if(cq.id<0){
					Ans[-cq.id]=bs1.qrank(cq.val);
				}else Ans[cq.id]=bs1.qmx(cq.val)^SB;
				nw++;
			}else break;
		}
	}
	if(l!=r-1)solve(ls,l,mid),solve(rs,mid,r);
}
#undef ls
#undef rs
#undef mid
void init(){
	scanf("%d%d",&n,&q);
	for(int i=1;i<=(n<<2);i++)qs[i].clear();
	for(int i=1;i<=n;i++)
		scanf("%d",&a[i]),a[i]^=SB;
	for(int t=1,l,r,x,op;t<=q;t++){
		scanf("%d%d%d%d",&op,&l,&r,&x);
		ins(1,1,n,l,r,op?x^SB:x,op?t:-t);
	}
}
void work(){
	solve(1,1,n);
	for(int i=1;i<=q;i++)printf("%d\n",Ans[i]);
}
int main(){
	pow2[0]=1;
	for(int i=1;i<=500000;i++)pow2[i]=pow2[i-1]*2%mod;
	int T;
	scanf("%d",&T);
	while(T--){
		init();
		work();
	}
	return 0;
}

```
