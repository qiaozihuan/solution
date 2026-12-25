相似题目：[P8173](https://www.luogu.com.cn/problem/P8173)。我碰巧做过那个题，所以秒了这个题的前半部分。

考虑如果一个图的某个子图不是良好的，这个图一定也不是良好的。所以考虑找到一个或几个最小的子图。显然，环不是良好的，不过这个题说了图中没有环，也就不用我们判这一点了。

链显然是合法的，而如果我们在链上再加一个结点，如下图，我们就可以依次执行 `1234356` 来把怪物抓住。类似的，可以在 $3$ 号点上加一堆点，通过类似 `12343738356` 的方式抓住。
![](https://cdn.luogu.com.cn/upload/image_hosting/xscmqiof.png)

那如果在 $4$ 下方加一个点呢？通过尝试可以发现，我们去 $4$ 和其下方的点时，怪物一定会回到 $2$ 那个方向，然后我们就爆了。所以这是不合法的，可以发现这就是我们要找的子图。

题目是问区间，由于“如果一个图的某个子图不是良好的，这个图一定也不是良好的”，我们可以用双指针求出每个左端点最多向右扩展到哪里，使得图仍然是良好的。具体的，我们需要维护每个结点的度数，每个结点周围度数 $\ge2$ 的结点的个数，周围度数 $\ge2$ 的结点的个数 $\ge3$ 的结点的个数。每次加入或删除一个点之后，我们需要更新这个点和与之相邻的点的信息，如果一个与之相邻的点度数从 $1$ 变成 $2$ 或从 $2$ 变成 $1$，那么还要更新其度数为 $2$ 时与其相邻的另一个点。注意这里不能直接更新所有与之距离 $\le2$ 的点，否则复杂度会假。

代码：

```cpp
#include<bits/stdc++.h>
using namespace std;
#define maxn 1000005
struct edge{
    int to,next;
}e[maxn<<1];
int n,m,q,h[maxn],tot,deg[maxn],num[maxn],cnt,ans[maxn];
void addedge(int u,int v){
    e[++tot].to=v;
    e[tot].next=h[u];
    h[u]=tot;
    return;
}
set<int> s[maxn];
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(nullptr);
    cin>>n>>m>>q;
    for(int i=1;i<=m;i++){
        int u,v;
        cin>>u>>v;
        addedge(u,v);
        addedge(v,u);
    }
    int pos=0;
    for(int i=1;i<=n;i++){
        if(!cnt&&pos<=n){
            while(true){
                pos++;
                if(pos>n){
                    break;
                }
                for(int j=h[pos];j;j=e[j].next){
                    if(e[j].to<i||e[j].to>pos){
                        continue;
                    }
                    deg[pos]++;
                    s[pos].insert(e[j].to);
                    if(deg[e[j].to]==1){
                        num[*s[e[j].to].begin()]++;
                        if(num[*s[e[j].to].begin()]==3){
                            cnt++;
                        }
                    }
                    deg[e[j].to]++;
                    s[e[j].to].insert(pos);
                    if(deg[e[j].to]>1){
                        num[pos]++;
                        if(num[pos]==3){
                            cnt++;
                        }
                    }
                }
                for(int j=h[pos];j;j=e[j].next){
                    if(e[j].to<i||e[j].to>pos){
                        continue;
                    }
                    if(deg[pos]>1){
                        num[e[j].to]++;
                        if(num[e[j].to]==3){
                            cnt++;
                        }
                    }
                }
                if(cnt){
                    break;
                }
            }
        }
        ans[i]=pos-1;
        for(int j=h[i];j;j=e[j].next){
            if(e[j].to<i||e[j].to>pos){
                continue;
            }
            if(deg[i]>1){
                num[e[j].to]--;
                if(num[e[j].to]==2){
                    cnt--;
                }
            }
        }
        for(int j=h[i];j;j=e[j].next){
            if(e[j].to<i||e[j].to>pos){
                continue;
            }
            deg[i]--;
            s[i].erase(e[j].to);
            if(deg[e[j].to]>1){
                num[i]--;
                if(num[i]==2){
                    cnt--;
                }
            }
            deg[e[j].to]--;
            s[e[j].to].erase(i);
            if(deg[e[j].to]==1){
                num[*s[e[j].to].begin()]--;
                if(num[*s[e[j].to].begin()]==2){
                    cnt--;
                }
            }
        }
    }
    for(int i=1;i<=q;i++){
        int l,r;
        cin>>l>>r;
        if(ans[l]>=r){
            cout<<"YES\n";
        }
        else{
            cout<<"NO\n";
        }
    }
	return 0;
}
```
