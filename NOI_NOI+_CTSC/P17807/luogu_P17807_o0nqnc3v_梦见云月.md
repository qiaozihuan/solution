😡

气死我了。

一开始直接上来暴力结果被卡常了。

这个暴力是简单的，枚举二进制下每个位，枚举 $d$，重构后跑 dp。

此处不过多赘述，我们考虑优化。

按位拆开，路径上只有四种值的变化对应关系。进行编号后，我们令 $f_{x,S}$ 表示 $x$ 的后代中，状态变化是 $S$ 的个数。

内层会枚举大量重复元素造成严重浪费，因此我们考虑怎么抵消。

路径间的传递只取决于 $(x,v,op)$ 这三个元素，前两项是 $0/1$，$op$ 是运算方法，也可以预处理。

根据具体数值，以及三种结算方式，我们就可以让 $f_{x,S}$ 贡献到答案中了，具体的根据 $0/1$ 和三种运算法则进行推导就好，不会很麻烦。

考虑对于每一种查询的 $d$，我们去重构树跑 dp，把对于每位的查询放到 dfs 之中，可以快速进行处理了。

当然还有一些其他小优化，都是比较简单的。

---

可能说的有点诡异，和 @[Genius_Star](979266) 论战的时候想到了更好的解释方法。

考虑 $d$ 比较小，可以暴力。

我们关心传递，传递视作函数，取决于 $0/1$ 和运算符，可以预处理来实现复合函数，转移的时候用复合函数。

暴力 $d$ 修改全树，从下往上，逐位考虑，用函数复合求 dp 值，再根据 $d$ 求最新值，带入求值。

然后计入答案数组，对于每个查询进行回复即可。



```cpp
#include <bits/stdc++.h>
using namespace std;
#define ll long long
int n, q;
ll a[200005];
ll val[100005];
vector<pair<int,int> > g[100005];

ll ans[105][100005][3];
int f[100005][61][4];

int ap[105];
int qd[100005];
int qx[100005];

const int edgeC[3][2]={{1,3},{0,1},{1,2}};
int tr[4][4];
int order[100005];
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	for (register int c0=0;c0<=1;c0++){
		for (register int c1=0;c1<=1;c1++){
			register int c=(c0<<1)|c1;
			for (register int j=0;j<4;j++){
				register int g0=(j>>1)&1;
				register int g1=j&1;
				register int w0=c0?g1:g0;
				register int w1=c1?g1:g0;
				tr[c][j]=(w0<<1)|w1;
			}
		}
	}
    cin>>n>>q;
    for (register int i=1;i<=n;i++){
    	cin>>a[i];
	}
    for (register int i=2;i<=n;i++){
        int p,s;
        cin>>p>>s;
        g[p].push_back(make_pair(i,s));
    }
    for (register int i=1;i<=q;i++){
    	cin>>qd[i]>>qx[i];
    	ap[qd[i]]=true;
	}
    
	int r=0;
    order[r++]=1;
    for (register int l=0;l<r;l++){
    	register int x=order[l];
    	register int sz=g[x].size();
    	for (register int i=0;i<sz;i++){
    		order[r++]=g[x][i].first;
		}
	}
    for (register int d=0;d<=100;d++){
    	if (!ap[d]){
    		continue;
		}
		ll maxVal=0;
		for (register int i=1;i<=n;i++){
			val[i]=a[i]+1LL*i*d;
			if (val[i]>maxVal){
				maxVal=val[i];
			}
		}
		register int maxB=0;
		while ((1LL<<(maxB+1))<=maxVal){
			maxB++;
		}
		for (register int idx=r-1;idx>=0;idx--){
			register int x=order[idx];
			if (g[x].empty()){
				continue;
			}
			for (register int b=0;b<=maxB;b++){
				f[x][b][0]=0;
				f[x][b][1]=0;
				f[x][b][2]=0;
				f[x][b][3]=0;
			}
			register int sz=g[x].size();
			for (register int i=0;i<sz;i++){
				register int v=g[x][i].first;
				register int opt=g[x][i].second;
				register int c0=edgeC[opt][0];
				register int c1=edgeC[opt][1];
				for (register int b=0;b<=maxB;b++){
					register int bv=(val[v]>>b)&1;
					register int c=bv?c1:c0;
					f[x][b][c]++;
					register int *tc=tr[c];
					register int *fv=f[v][b];
					f[x][b][tc[0]]+=fv[0];
					f[x][b][tc[1]]+=fv[1];
					f[x][b][tc[2]]+=fv[2];
					f[x][b][tc[3]]+=fv[3];
				}
			}
			ll orAns=0, andAns=0, xorAns=0;
			for (register int b=0;b<=maxB;b++){
				register int *fx=f[x][b];
				register int sum=fx[0]+fx[1]+fx[2]+fx[3];
				register int bx=(val[x]>>b)&1;
				register int sm;
				if (bx){
					sm=fx[1]+fx[3];
				}
				else{
					sm=fx[2]+fx[3];
				}
				ll bit=1LL<<b;
				if (sm>0){
					orAns|=bit;
				}
				if (sum>0 && sm==sum){
					andAns|=bit;
				}
				if (sm&1){
					xorAns|=bit;
				}
			}
			ans[d][x][0]=orAns;
			ans[d][x][1]=andAns;
			ans[d][x][2]=xorAns;
		}
	}
    for (register int i=1;i<=q;i++){
        register int d=qd[i];
		register int x=qx[i];
        cout<<ans[d][x][0]<<' '<<ans[d][x][1]<<' '<<ans[d][x][2]<<'\n';
    }
    return 0;
}
```
