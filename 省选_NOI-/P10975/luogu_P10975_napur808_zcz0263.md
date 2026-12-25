### 做法
因为 $h,w$ 较小，所以考虑状压 DP。

设 $f_{i,S}$ 表示正在填的是第 $i$ 行，$S$ 中二进制位为 $1$ 的位置表示第 $i$ 行此列的位置要和 $i+1$ 行的对应位置合起来放置一个矩形（即钦定预留给下一行向上放矩形的位置）。

考虑什么样的 $f_{i-1,T}$ 可以转移到 $f_{i,S}$。  
第一种是不可能有 $i,i-1$ 行的同一列都预留给下面的位置，因为这样 $i-1$ 行钦定的矩形就没有下半部分了；  
第二种首先要考虑某一列若在 $S$ 或 $T$ 中对应位置为 $1$，则这个位置一定被一个矩阵占住了，第 $i$ 行剩余的列中连续 $0$ 的个数一定为偶数，因为这些格子不可能被 $i+1$ 行的格子填上了（没有钦定预留），也没有被 
$i-1$ 行的格子填上，所以一定是被横着摆放的矩形占据，如果个数为奇数则放不满。

我们发现检测上述第二种条件时复杂度会多乘一个 $m$，所以预处理所有可能性即可。

目标状态：因为放到第 $n$ 行之后不能再向下放，所以目标状态为 $f_{n,0}$。

一组数据内的时间复杂度为 $O(n\times 4^m)$。
### 代码

```cpp
#include<bits/stdc++.h>
//#include<bits/extc++.h>
using namespace std;
using namespace __gnu_cxx;
//using namespace __gnu_pbds;
#define int long long
#ifndef int
#define INF INT_MAX
#endif
#ifdef int
#define INF LLONG_MAX
#endif
#define pii pair<int,int>
#define vi vector<int>
#define vvi vector<vi>
#define pipii pair<int,pii>
#define vpii vector<pair<int,int>>
#define _max(x,y) (((x)>(y))?(x):(y))
#define _min(x,y) (((x)<(y))?(x):(y))
#define max(...) max({__VA_ARGS__})
#define min(...) min({__VA_ARGS__})
#define tomax(x,...) ((x)=max((x),__VA_ARGS__))
#define tomin(x,...) ((x)=min((x),__VA_ARGS__))
#define tomx(x,...) tomax(x,__VA_ARGS__)
#define tomn(x,...) tomin(x,__VA_ARGS__)
#define link tfshtrj
#define y1 drshzhsrd
#define mkp make_pair
#define pb push_back
#define eb(...) emplace_back(__VA_ARGS__)
#define rep(x,y,z) for(int x=(y);x<=(z);x++)
#define per(x,y,z) for(int x=(y);x>=(z);x--)
#define all(x) x.begin(),x.end()
#define allt(x,y,z) x.begin()+y,x.begin()+z
#define fi first
#define se second
//
bitset<1<<12> mp;
int n,m,f[12][1<<12];
void solve(){
	f[0][0]=1;
	rep(i,0,(1<<m)-1){
		bool cnt=0,can=0;
		rep(j,0,m-1){
			if((i>>j)&1) can|=cnt,cnt=0;
			else cnt^=1;
		}
		mp[i]=!(can|cnt);
	}
	rep(i,1,n){
		rep(j,0,(1<<m)-1){
			//	f[i][j]=0;
			rep(k,0,(1<<m)-1){
				if((!(k&j))&&(mp[k|j])){
					f[i][j]+=f[i-1][k];
				}
			}
		}
	}
	cout<<f[n][0]<<"\n";
}
main(){
	ios::sync_with_stdio(0),cin.tie(nullptr);
	while(cin>>n>>m,n|m){
		solve();
		mp=0;
		memset(f,0,sizeof(f));
	}
}

```
