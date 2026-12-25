考虑反悔贪心。

首先，优惠价最小的 $k$ 个数用优惠卷，设当前已经花了 $x$ 元。

如果买 $i$ 用优惠卷的价格 $<$ 原价则反悔，反悔后第 $j$ 件物品退回原价，即：

$$x-c_j+p_j+c_i>x+p_i$$

整理得：

$$p_j-c_j>p_i-c_i$$

我们设 $p_i-c_i=pc_i$，如果存在一个 $pc_j<pc_i$ 则反悔，可以使用小根堆优化。


```cpp
#include<bits/stdc++.h>
#define endl '\n'
#define int long long
#define maxn 50000+5
using namespace std;
inline int read(){int x=0,f=1;char ch=getchar();while (ch<'0'||ch>'9'){if (ch=='-') f=-1;ch=getchar();}while (ch>='0'&&ch<='9'){x=x*10+ch-48;ch=getchar();}return x*f;}
int n,k,m,c[maxn],p[maxn],ans;
bool vis[maxn];
priority_queue<pair<int,int>,vector<pair<int,int>>,greater<pair<int,int>>>qp,qc;
priority_queue<int,vector<int>,greater<int>>pc;
signed main(){
    cin >> n >> k >> m;
    for(int i=1;i<=n;i++){
        cin >> p[i] >> c[i];
        qp.push(make_pair(p[i],i));
        qc.push(make_pair(c[i],i));
    }
    for(int i=1;i<=k;i++){
        pc.push(0);
    }
    while(qp.size()){
        pair<int,int>x=qp.top(),y=qc.top();
        if(vis[x.second]){
            qp.pop();
            continue;
        }if(vis[y.second]){
            qc.pop();
            continue;
        }
        if(pc.top()>x.first-y.first){
            m-=x.first;
            qp.pop();
            vis[x.second]=1;
        }else{
            m-=y.first+pc.top();
            qc.pop();
            pc.pop();
            vis[y.second]=1;
            pc.push(p[y.second]-c[y.second]);
        }
        if(m>=0){ans++;}
        else{break;}
    }
    cout << ans;
    return 0;
}
```
