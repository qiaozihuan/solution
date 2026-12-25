## Solution

常数偏大的题解，无法通过此题，但是思路可以借鉴。

首先发现决策单调性，考虑 $l2_i=r2_i$ 的情况，将这些询问挂在第一个序列的线段树上。而在这个线段树上的一个区间 $[l,r]$ 表示使用第一个序列中 $[l,r]$ 的元素，和第二个序列的最优解结构。发现 $[l,r]$ 每个元素对应第二个元素中的区间，从下往上合并即可。

然后对于一般的询问，可以把第二个序列分块，每一块分治优化 dp 之后 RMQ。散块视为 $l2=r2$，总复杂度平衡之后为 $O(n\sqrt{n}\log n)$ 难以通过。

这里实现的一个难点是线段树区间的合并，让 $[l,r,v]$ 表示第二个序列中 $[l,r]$ 的最大最优决策是 $v$。合并之后一定是左区间的后缀加上右区间的前缀。扫描右区间的决策，看左区间的决策能不能比它更优，如果可以就二分。这里时间复杂度 $O(n\log n)$。

## Code


```
#include <bits/stdc++.h>
using namespace std;
std::vector<long long> build_teams(std::vector<int> A1, std::vector<int> B1, std::vector<int> A2, std::vector<int> B2, std::vector<int> L1, std::vector<int> R1, std::vector<int> L2, std::vector<int> R2);


typedef long long ll;
template<typename T>
void chmin(T &x,T y){if(x>y)x=y;}
template<typename T>
void chmax(T &x,T y){if(x<y)x=y;}
int n,m,q,B,cB;
const int MAXN=100010;
ll a1[MAXN],a2[MAXN],b1[MAXN],b2[MAXN];
int lB[MAXN],rB[MAXN],bel[MAXN];
ll f[20][MAXN];
ll askf(int l,int r){int k=__lg(r-l+1);return max(f[k][l],f[k][r-(1<<k)+1]);}
ll calc(int x,int y){return (a1[x]+a2[y])*(b1[x]+b2[y]);}
void solve1(int ql,int qr,int l,int r){
	if(ql>qr)return;
	int qm=ql+qr>>1,p=l;
	for(int i=l+1;i<=r;++i)
		if(calc(qm,i)>calc(qm,p))
			p=i;
	f[0][qm]=calc(qm,p);
	solve1(ql,qm-1,p,r);
	solve1(qm+1,qr,l,p);
}
vector<ll> oans;
struct Itv{
	int l,r,v;
	Itv(int l,int r,int v):l(l),r(r),v(v){}
};
vector<Itv> a[MAXN<<2];
void seg_dfs(int x,int L=0,int R=n-1){
	if(L==R){
		a[x].emplace_back(Itv(0,m-1,L));
	}else{
		int mid=L+R>>1;
		seg_dfs(x<<1,L,mid);
		seg_dfs(x<<1|1,mid+1,R);
		int p=0,q=0,l,r;
		while(q<a[x<<1|1].size()){
			Itv &P=a[x<<1][p],&Q=a[x<<1|1][q];
			while(p<a[x<<1].size()&&P.l<=Q.r){
				l=max(P.l,Q.l),r=min(P.r,Q.r);
				if(calc(P.v,r)<=calc(Q.v,r)){
					if(P.r<=Q.r)p++;
					else{
						break;
					}
				}
				else{
					int qmid;
					while(l<r){
						qmid=l+r>>1;
						if(calc(P.v,qmid)>calc(Q.v,qmid))r=qmid;
						else l=qmid+1;
					}
					if(Q.l<=l-1)a[x].emplace_back(Itv(Q.l,l-1,Q.v));
					q=a[x<<1|1].size();
					a[x].emplace_back(Itv(l,P.r,P.v));++p;
					while(p<a[x<<1].size())a[x].emplace_back(a[x<<1][p++]);
					break;
				}
			}
			if(q==a[x<<1|1].size())break;
			a[x].emplace_back(a[x<<1|1][q++]);
		}
	}
}
int sg_pt[MAXN<<2];
void add_q(int x,int l,int r,int v,int id,int L=0,int R=n-1){
	if(l<=L&&R<=r){
		while(a[x][sg_pt[x]].r<v)++sg_pt[x];
		chmax(oans[id],calc(a[x][sg_pt[x]].v,v));
	}else{
		int mid=L+R>>1;
		if(l<=mid)add_q(x<<1,l,r,v,id,L,mid);
		if(r>mid)add_q(x<<1|1,l,r,v,id,mid+1,R);
	}
}
vector<int> qq[MAXN];
std::vector<long long> build_teams(std::vector<int> A1, std::vector<int> B1, std::vector<int> A2, std::vector<int> B2, std::vector<int> L1, std::vector<int> R1, std::vector<int> L2, std::vector<int> R2) {
	n=A1.size(),m=A2.size(),q=L1.size();
	B=80,cB=(m+B-1)/B;
	for(int i=0;i<cB;++i){
		lB[i]=i*B,rB[i]=min(m-1,i*B+B-1);
		for(int j=lB[i];j<=rB[i];++j)bel[j]=i;
	}
	oans.resize(q,0);
	for(int i=0;i<n;++i)a1[i]=A1[i],b1[i]=B1[i];
	for(int i=0;i<m;++i)a2[i]=A2[i],b2[i]=B2[i];
	for(int i=0;i<cB;++i){
		solve1(0,n-1,lB[i],rB[i]);
		for(int j=1;j<=__lg(n);++j)
			for(int k=n-1-(1<<j)+1;k>=0;--k)
				f[j][k]=max(f[j-1][k],f[j-1][k+(1<<j-1)]);
		for(int j=0;j<q;++j)
			if(L2[j]<=lB[i]&&rB[i]<=R2[j])
				chmax(oans[j],askf(L1[j],R1[j]));
	}
	cerr<<"B "<<B<<" "<<cB<<endl;
	cerr<<(double)clock()/CLOCKS_PER_SEC*1000<<endl;
	seg_dfs(1);
	int cc=0;
	for(int i=0;i<q;++i){
		int &l1=L1[i],&r1=R1[i],&l2=L2[i],&r2=R2[i];
		int p=bel[l2],q=bel[r2];
		if(p==q){
			for(int b=l2;b<=r2;++b){
				++cc;
				qq[b].emplace_back(i);
			}
		}else{
			for(int b=l2;b<=rB[p];++b){
				++cc;
				qq[b].emplace_back(i);
			}
			for(int b=lB[q];b<=r2;++b){
				++cc;
				qq[b].emplace_back(i);
			}
		}
	}
	cerr<<"cc "<<cc<<endl;
	cerr<<(double)clock()/CLOCKS_PER_SEC*1000<<endl;
	for(int b=0;b<m;++b)for(auto &x:qq[b])add_q(1,L1[x],R1[x],b,x);
	cerr<<(double)clock()/CLOCKS_PER_SEC*1000<<endl;
	return oans;
}
```
