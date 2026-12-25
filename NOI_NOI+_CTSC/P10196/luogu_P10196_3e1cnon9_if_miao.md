贡献是 $3$ 的若干次方要你做的事就很明显。

也就是最小化数列所有位置总和。

先考虑 $m$ 递增怎么做。

由于限制永远是 $[1,m]$，故维护数列呈不增序列一定不劣，相当于若干个段一个个从后往前合并。

现在 $m$ 不递增。

手玩一下发现可以把这个限制后面不在此限制中的位置挖到前面来，可以减少一些花费。

对于限制内的位置做法没有变。

对于限制后面的位置由于数列的不增性多挖肯定不优，我们也能够知道最多挖多少个过去，且肯定是尽量挖大的过去。

这里使用了极其丑陋的珂朵莉树+线段树的做法，不推荐学习，二者实现的部分应该都可以用同一个数据结构同时实现。我更倾向于用珂树因为 ~~珂朵莉很可爱~~ 题目中涉及非常多的连续段合并和修改。

每次询问至多为序列新增 $O(1)$ 个连续段，若我们需要重复对序列操作则每次都会合并两个段，容易分析出复杂度为带有巨大常数的 $O(n(\log n+\log V))$，但可以通过此题。

```cpp
#include <bits/stdc++.h>
#define lint __int128
#define int long long
#define fi first
#define se second
#define Il inline
#define vec vector
#define pb push_back
#define IT ::iterator
#define p_q priority_queue

using namespace std;
typedef long long ll;
typedef pair<int,int> pii;
typedef unsigned long long ull;
typedef double db;
const int N=1e6,mod=1e9+7,Inf=1e18;
const db eps=1e-9,pi=acos(-1.0);

// bool P1;

Il int qpow(int x,int y){
	int t=1ll;
	for(;y;y>>=1ll,x=x*x%mod){
		if(y&1ll){
			t=t*x%mod;
		}
	}
	return t;
}

Il int F(int x){
	return x?qpow(3,x-1):0ll;
}

int Q;
int sm[(N<<2)+5],tg[(N<<2)+5],ss[(N<<2)+5],Tg[(N<<2)+5];
struct Cho{
	int l,r,le;mutable int va;
	Il bool operator <(const Cho &s)const{
		return l^s.l?l<s.l:r<s.r;
	}
};
set<Cho>odt;

Il set<Cho>IT split(int ps){
	set<Cho>IT it=odt.lower_bound({ps,-1,-1,-1});
	if(it!=odt.end()&&it->l==ps)return it;
	it--;
	if((it->r)<ps)return odt.end();
	int tl=it->l,tr=it->r,tv=it->va;
	odt.erase(it),odt.insert({tl,ps-1,ps-tl,tv});
	return odt.insert({ps,tr,tr-ps+1,tv}).fi;
}

Il set<Cho>IT meg(int l,int r,int x){
	set<Cho>IT ir=split(r+1),il=split(l);odt.erase(il,ir);
	return odt.insert({l,r,r-l+1,x}).fi;
}

Il void pown(int p,int l,int r){
	if(tg[p]<0)return;
	int mid=(l+r)>>1;
	ss[p<<1]=tg[p]*(mid-l+1),ss[p<<1|1]=tg[p]*(r-mid);
	sm[p<<1]=Tg[p]*(mid-l+1)%mod,sm[p<<1|1]=Tg[p]*(r-mid)%mod;
	tg[p<<1]=tg[p<<1|1]=tg[p],Tg[p<<1]=Tg[p<<1|1]=Tg[p],tg[p]=Tg[p]=-1;
	return;
}

Il void cov(int ql,int qr,int l,int r,int p,int x,int y){
	if(ql<=l&&r<=qr){
		ss[p]=(r-l+1)*x,sm[p]=(r-l+1)*y%mod,tg[p]=x,Tg[p]=y;
		return;
	}
	int mid=(l+r)>>1;pown(p,l,r);
	if(ql<=mid){
		cov(ql,qr,l,mid,p<<1,x,y);
	}
	if(qr>mid){
		cov(ql,qr,mid+1,r,p<<1|1,x,y);
	}
	sm[p]=(sm[p<<1]+sm[p<<1|1])%mod,ss[p]=ss[p<<1]+ss[p<<1|1];
	return;
}

Il int qsm(int ql,int qr,int l,int r,int p){
	if(ql<=l&&r<=qr)return ss[p];
	int mid=(l+r)>>1,t=0;pown(p,l,r);
	if(ql<=mid){
		t+=qsm(ql,qr,l,mid,p<<1);
	}
	if(qr>mid){
		t+=qsm(ql,qr,mid+1,r,p<<1|1);
	}
	return t;
}

Il void chg(set<Cho>IT it,bool ff){
	if(ff){
		cov(it->l,it->r,1,N,1,it->va,F(it->va));
	}else{
		cov(it->l,it->r,1,N,1,0,0);
	}
	return;
}

// bool P2;

signed main(){
	ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
	// cout<<abs((&P1)-(&P2))/1024/1024;return 0;
	for(int i=0;i<=(N<<2);i++){
		tg[i]=-1;
	}
	cin>>Q,odt.insert({1,N,N,0});
	while(Q--){
		int p,x;cin>>p>>x,x-=qsm(1,p,1,N,1);int cnt=x;
		if(p<N){
			while(cnt>0){
				set<Cho>IT it=split(p+1);int l=it->l,r=it->r,va=it->va,le=it->le;
				if(!va)break;
				if(r==N){
					chg(it,0);
					if(va*le<=cnt){
						it->va=0;
						break;
					}
					if(cnt%le){
						int t=cnt/le,tt=cnt%le;set<Cho>IT It=split((it->r)-tt+1);
						It->va-=t+1,chg(It,1);
						It--,It->va-=t,chg(It,1);
					}else{
						it->va-=cnt/le,chg(it,1);
					}
					break;
				}else{
					set<Cho>IT It=it;It++;int dt=va-(It->va);
					if(dt*le<=cnt){
						chg(it,0),chg(It,0);
						it=meg(l,It->r,It->va),chg(it,1),cnt-=dt*le;
						continue;
					}
					if(cnt%le){
						int t=cnt/le,tt=cnt%le;it=split((it->r)-tt+1);
						chg(it,0),it->va-=t+1,chg(it,1),it--;
						chg(it,0),it->va-=t,chg(it,1);
					}else{
						chg(it,0),it->va-=cnt/le,chg(it,1);
					}
					break;
				}
			}
		}
		while(x>0){
			set<Cho>IT it=split(p+1);it--;int l=it->l,r=it->r,va=it->va,le=it->le;
			if(l==1){
				chg(it,0);
				if(x%le){
					int t=x/le,tt=x%le;set<Cho>IT It=split(tt+1);
					It->va+=t,chg(It,1),It--;
					It->va+=t+1,chg(It,1);
				}else{
					it->va+=x/le,chg(it,1);
				}
				break;
			}else{
				set<Cho>IT It=it;It--;int dt=(It->va)-va;
				if(dt*le<=x){
					chg(it,0),chg(It,0);
					it=meg(It->l,r,It->va),chg(it,1),x-=dt*le;
					continue;
				}
				if(x%le){
					int t=x/le,tt=x%le;it=split(l+tt);
					chg(it,0),it->va+=t,chg(it,1),it--;
					chg(it,0),it->va+=t+1,chg(it,1);
				}else{
					chg(it,0),it->va+=x/le,chg(it,1);
				}
				break;
			}
		}
		cout<<sm[1]<<'\n';
	}
	return 0;
}
```
