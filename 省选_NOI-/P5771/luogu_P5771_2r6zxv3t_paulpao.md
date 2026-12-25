### Solution
我们要找出原序列的一个子序列使得任意两数之和均为合数，如果我们把任意满足 $x_i+x_j$ 为素数的 $(i,j)$ 之间连一条边，那么问题就转化为求这个图的最大独立集。然而一般图的最大独立集问题是 NP 问题，没法做，怎么办？

观察到除了 $1+1=2$，任意满足 $x_i$ 与 $x_j$ 同奇偶的 $(i,j)$ 必不连边，那么就转化成了**二分图最大独立集**，即点数与最大匹配数之差。直接跑二分图匹配即可。

最后还有一个问题：$1$ 怎么处理，由于 $2$ 是素数，所以合法序列中必定不存在两个 $1$，把多余的 $1$ 删掉即可，这样 $1$ 就和其他素数的性质没有差别了，可以直接匹配。

提前预处理素数集合 $P$，每次判断连边的两点是否满足 $(x_i+x_j)\in P$，匹配复杂度 $O(nm)$，预处理复杂度 $O(n^2\log n)$。
### Code
```cpp
#include<iostream>
#include<vector>
#include<set>
#include<cstring>
#define int long long
using namespace std;
const int N=5005,V=500000;
vector<int> r[N];
int n,nn;
int aa[N];
int a[N];
int vis[N];
int b[V];
int cnt,ss[V];
int mt[N];
set<int> pr;
bool match(int u){
    for(int i=0;i<r[u].size();i++){
        if(vis[r[u][i]]) continue;
        vis[r[u][i]]=1;
        if(!mt[r[u][i]]||match(mt[r[u][i]])){
            mt[r[u][i]]=u;
            return 1;
        }
    }
    return 0;
}
void sss(){
    for(int i=2;i<=V;i++){
		if(b[i]==0){
            pr.insert(i);
            ss[++cnt]=i;
		}
		for(int j=1;i*ss[j]<=V;j++){
			b[i*ss[j]]=1;
			if(i%ss[j]==0) break;
		}
	}
}
signed main(){
    sss();
    cin>>nn;
    for(int i=1;i<=nn;i++){
        cin>>aa[i];
    }
    int f1=0;
    for(int i=1;i<=nn;i++){
        if(aa[i]!=1){
            a[++n]=aa[i];
        }
        if(aa[i]==1 && f1==0){
            f1=1;
            a[++n]=aa[i];
        }
        
    }
    for(int i=1;i<=n;i++){
        if(a[i]%2){
            for(int j=1;j<=n;j++){
                if(a[j]%2==0){
                    if(pr.count(a[i]+a[j])>=1){
                        r[i].push_back(j);
                        r[j].push_back(i);
                 //     cout<<i<<' '<<j<<endl;
                    }
                }
            }
        }
    }
    
    int ans=0;
    for(int i=1;i<=n;i++){
        if(a[i]%2==1) continue;
        memset(vis,0,sizeof(vis));
        if(match(i)){
            ans++;
        }
    }
    cout<<n-ans;
    return 0;
}
```
