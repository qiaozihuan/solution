> [减弱版题解](https://www.luogu.com.cn/article/9hhqft87)

注意到交互库会求出一个欧拉序。我们只需要在第一轮选择随便选择一个根，然后让第二轮能辨别出欧拉序上每条边是向上还是向下即可。如果知道了欧拉序上每一步的上下方向，只需要先找到最浅的唯一一个点（即第一轮时选择的根），然后用一个栈就可以构造出原树。

只有两种颜色时，标识点的深浅不太容易。先换个思路，如果我们可以给边染上两种颜色，让每个点向上的边和向下的边颜色不同：
- 在第一轮，这个构造是简单的，只需要每一层的边轮流染为黑色和白色即可。
- 在第二轮，如果我们已经知道了起点向上是黑色还是白色，那么每走一步，当前节点向上的边的颜色就切换一次，我们就可以辨别出每一步是向上还是向下了。
  - 可是，我们一开始并不知道起点向上是黑色还是白色；取决于这个颜色是黑是白，我们（可能）可以构造出两棵树，一个会找到正确的根，另一个会把最深的叶子当成根。
  - 为了区分这两种情况，我们在第一轮，让根连接的边都是白色，这样第二轮就必须以连接白色边的节点为根。问题是，如果最深的叶子与根的距离是奇数，这个方法同样无法区分两种情况。
  - 既然这样，我们在第一轮选择根的时候，就让最深的叶子与根的距离是偶数。找到直径的一个端点，如果其与另一个端点的距离是偶数，就取它自身为根；否则，取其邻居为根。

上面的染色都是针对边的；我们让相邻节点颜色不同代表黑色边，颜色相同代表白色边，从而用点的颜色表示边的颜色。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=4e5+10;

namespace round1{

vector<int> to[N];
int col[N];
void ss(int x,int fa,int w){
    for(int u:to[x]){
        if(u==fa)continue;
        col[u]=(col[x]+w)%2;
        ss(u,x,(w+1)%2);
    }
}
pair<int,int> ss2(int x,int fa){
    pair<int,int> dis{0,x};
    for(int u:to[x]){
        if(u==fa)continue;
        auto res=ss2(u,x);
        res.first++;
        dis=max(dis,res);
    }
    return dis;
}
void main(){
    int T;cin>>T;
    while(T--){
        int n;cin>>n;
        for(int i=1;i<n;i++){
            int u,v;cin>>u>>v;
            to[u].push_back(v);
            to[v].push_back(u);
        }
        auto p1=ss2(1,0);
        auto p2=ss2(p1.second,0);
        int rt=p1.second;
        if(p2.first%2==1){
            rt=to[p1.second][0];
        }
        // cerr<<"rt "<<rt<<endl;
        ss(rt,0,0);
        for(int i=1;i<=n;i++){
            cout<<col[i]<<" ";
            to[i].clear();
        }
        cout<<"\n";
    }
}

}
namespace round2{

int col[N],col_[N];
int stk_[N*2],*stk=stk_+N,top=0;
int cnt=0;
int upcnt[N];
void main(){
    int T;cin>>T;
    while(T--){
        int n;cin>>n;

        for(int i=1;i<=n*2-1;i++)cin>>col_[i];

        if(n==2){
            cout<<"1 2"<<"\n";
            continue;
        }
        
        vector<pair<int,int>>ans;
        for(int K=1000000;K<=1000001;K++){
            for(int i=1;i<=n*2-1;i++)col[i]=col_[i];
            // cerr<<"!! "<<K%2<<endl;
            cnt=top=0;
            ans.clear();
            for(int i=1;i<=n;i++)upcnt[i]=0;
            int dep=0;
            int mindep=0,mindepv=1;
            for(int i=2;i<=n*2-1;i++){
                if(col[i]%2==(col[i-1]+dep+K)%2){
                    // cerr<<dep<<" "<<(col[i]+col[i-1])%2<<" down"<<endl;
                    dep++;
                }else{
                    // cerr<<dep<<" "<<(col[i]+col[i-1])%2<<" up"<<endl;
                    dep--;
                }
                if(dep<mindep){
                    mindep=dep;
                    mindepv=i;
                }
            }
            // cerr<<" -> "<<mindepv<<endl;
            rotate(col+1,col+mindepv,col+n*2-1);
            col[n*2-1]=col[1];
            // for(int i=1;i<=n*2-1;i++)cerr<<"> "<<col[i];cerr<<endl;

            dep=mindep;
            stk[top]=++cnt;
            bool ok=1;
            if((dep+K)%2==1){
                continue;
            }
            for(int i=2;i<=n*2-1;i++){
                if(col[i]%2==(col[i-1]+dep+K)%2){
                    // go down
                    stk[++top]=++cnt;
                    // cout<<stk[top-1]<<" "<<stk[top]<<"\n";
                    ans.push_back({stk[top-1],stk[top]});
                    ++dep;
                    // cerr<<dep<<" "<<(col[i]+col[i-1])%2<<" down"<<endl;
                }else{
                    // cerr<<dep<<" "<<(col[i]+col[i-1])%2<<" "<<stk[top]<<" up"<<endl;
                    --top;
                    --dep;
                }
            }
            break;
        }
        for(auto [i,j]:ans)cout<<i<<" "<<j<<"\n";
    }
}
    
}

int main(){
    string s;cin>>s;
    if(s=="first")round1::main();
    else round2::main();
}

```
