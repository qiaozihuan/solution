# 思路

$k$ 过大，可能是矩阵快速幂。矩阵快速幂擅长固定长度时路径个数，用二分来固定。

带权图直接拆成 $O(nc)$ 个点（经典套路）。具体地，点 $(i,w)$ 表示还有 $w$ 的时间才能走到点 $i$，$(i,w)$ 向 $(i,w-1)$ 连边，$(u,0)$ 向 $(v,c-1)$ 连边。

直接做是 $O(c^3n^3\log^2 k)$ 的，是$7\times 10^9$，爆炸了。

看上去没什么可优化的，突破口肯定在矩阵快速幂本身（类似倍增求 LCA 时的方式）。矩阵快速幂是倍增，现在又有二分，直接用倍增代替二分就能做到 $O(c^3n^3\log k)$，过了。

实现上，为了避免溢出，可以把答案跟 $k$ 取 $\min$。

# AC  CODE

```c++
#include <iostream>
#define ll long long
using namespace std;

const int LOGK=63,NC=125;

ll k;
inline ll multi(ll a,ll b){
	if(!a || !b) return 0;
	if(a>k/b) return k;
	return a*b;
}
struct matrix{
	ll arr[NC][NC],n,m;
	matrix(){}
	matrix(int _n,int _m){
		n=_n;m=_m;
		for(int i=0;i<=n;++i){
			for(int j=0;j<=m;++j){
				arr[i][j]=0;
			}
		}
	}
	matrix operator*(const matrix& b){
		const matrix& a=*this;
		matrix c(a.n,b.m);
		for(int i=0;i<=a.n;++i){
			for(int j=0;j<=b.m;++j){
				for(int r=0;r<=a.m;++r){
//					cout<<i<<' '<<j<<' '<<r<<endl;
					c.arr[i][j]=min(k,c.arr[i][j]+multi(a.arr[i][r],b.arr[r][j]));
				}
			}
		}return c;
	}
//	void print(){
//		for(int i=0;i<=n;++i){
//			for(int j=0;j<=m;++j){
//				cout<<arr[i][j]<<' ';
//			}cout<<'\n';
//		}cout<<'\n';
//	}
};

matrix trpow[LOGK]; 

int main(){
	ios::sync_with_stdio(false);
	cin.tie(0);cout.tie(0);
	
	int n,m;
	cin>>n>>m>>k;
	
	matrix st(0,3*n),tr(3*n,3*n);
	for(int i=1;i<=n;++i) st.arr[0][i]=1;
	st.arr[0][0]=-n;
	for(int i=1;i<=n;++i){
		++tr.arr[i][0];
		++tr.arr[n+i][i];
		++tr.arr[n+n+i][n+i];
	}++tr.arr[0][0];
	for(int i=1;i<=m;++i){
		int u,v,c;
		cin>>u>>v>>c;
		++tr.arr[u][(c-1)*n+v];
	}
	st=st*tr;
	for(int j=0;j<LOGK;++j){
		trpow[j]=tr;
		tr=tr*tr;
	}ll ans=0;
	for(int j=LOGK-1;j>=0;--j){
		matrix nm=st*trpow[j];
//		nm.print();
		if(nm.arr[0][0]<k){
			st=nm;
			ans|=(1ll<<j);
		}
	}cout<<(ans<=5*k?ans+1:-1);
	return 0; 
}
```
