首先考虑假若没有颜色限制，直接挑一个哈密顿路径走即可，有颜色限制不妨猜测也能找到一条哈密顿路径。

考虑对于每个点增量构造从其出发的哈密顿路径，不妨认为增量前的哈密顿路径形如 $x \to y \to z$，其中 $x \to y$ 是一段同色路径，$y \to z$ 是一段同色路径（与 $x \to y$ 颜色不同），当你插入点 $w$ 时，如果 $(w,y)$ 与 $y \to z$ 同色，可以直接把 $w$ 放到 $y$ 前面一个，否则可以把 $w$ 放到 $y$ 后面一个，考虑维护 $x \to y$ 的路径和 $y \to z$ 的路径，倒着存 $y \to z$ 的路径的话，就只需要支持 push_back 和 pop_back 之类的操作，vector 即可维护，但是需要注意如果一个 vector 空了之后需要交换两个 vector 的地位并将 vector 内部顺序翻转过来，我们不希望这种事情发生太多次，注意到这种事情发生时一定会满足插入的点到 $x$ 的边的颜色与前面的点不同，因此按照每个点到 $x$ 的边的颜色分类后加入点即可保证只会有 $O(1)$ 次翻转，因此时间复杂度为 $O(n^2)$。


```cpp
#include<bits/stdc++.h>
using namespace std;
const int maxn = 2e3+114;
vector<int> R[maxn],B[maxn];
char E[maxn][maxn];
int p[maxn];
int n;
int main(){
    ios::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
    cin>>n;
    for(int i=1;i<=n;i++) p[i]=i;
    for(int i=2;i<=n;i++){
        for(int j=1;j<i;j++) cin>>E[i][j],E[j][i]=E[i][j];
    }
    for(int i=1;i<=n;i++){
        bool f=0;
        p[1]=i;
        int l=2,r=n;
        for(int j=1;j<=n;j++){
            if(i!=j){
                if(E[i][j]=='R') p[l++]=j;
                else p[r--]=j;
            }
        }
        for(int k=1;k<=n;k++){
            int j=p[k];
            if(i!=j){
                if(R[i].size()==0&&B[i].size()==0){
                    if(E[i][j]=='R') R[i].push_back(j),f=0;
                    else B[i].push_back(j),f=1;
                }else if(f==0){
                    if(E[j][R[i].back()]=='R'){
                        R[i].push_back(j);
                        if(B[i].size()>0&&E[j][B[i].back()]=='R'){
                            R[i].push_back(B[i].back());
                            B[i].pop_back();
                        }
                    }else{
                        B[i].push_back(R[i].back());
                        R[i].pop_back();
                        if(R[i].size()>0){
                            if(E[R[i].back()][j]=='R') R[i].push_back(j);
                            else B[i].push_back(j);
                        }else{
                            if(E[i][j]=='R') R[i].push_back(j);
                            else B[i].push_back(j),f=1,reverse(B[i].begin(),B[i].end());
                        }
                    }
                }else{
                    if(E[j][B[i].back()]=='B'){
                        B[i].push_back(j);
                        if(R[i].size()>0&&E[j][R[i].back()]=='B'){
                            B[i].push_back(R[i].back());
                            R[i].pop_back();
                        }
                    }else{
                        R[i].push_back(B[i].back());
                        B[i].pop_back();
                        if(B[i].size()>0){
                            if(E[B[i].back()][j]=='B') B[i].push_back(j);
                            else R[i].push_back(j);
                        }else{
                            if(E[i][j]=='B') B[i].push_back(j);
                            else R[i].push_back(j),f=0,reverse(R[i].begin(),R[i].end());
                        }
                    }
                }
            }
        }
        if(f==0){
            cout<<n<<"\n";
            cout<<i<<" ";
            for(int x:R[i]) cout<<x<<" ";
            reverse(B[i].begin(),B[i].end());
            for(int x:B[i]) cout<<x<<" ";
            cout<<"\n";
        }else{
            cout<<n<<"\n";
            cout<<i<<" ";
            for(int x:B[i]) cout<<x<<" ";
            reverse(R[i].begin(),R[i].end());
            for(int x:R[i]) cout<<x<<" ";
            cout<<"\n";
        }
    }
    return 0;
}
```
