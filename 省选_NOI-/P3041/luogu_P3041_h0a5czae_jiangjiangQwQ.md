### 提示
每次添加完一个字符后，如果能与之前的字符形成新的组合技，那么如何快速计算新的组合技数呢？
### 思路
我们可以使用 AC 自动机来快速计算每次添加字符产生的新贡献，先将所有的组合技插入到 Trie 树中，那么贡献就是**新串在 Trie 树上的后缀字符串的总个数**。所以在建完自动机后对每个结点 $u$ 求出 $u$ 表示的字符串的后缀字符串个数 $val_u$。设 $f_{i,j}$ 表示在 Trie 树上一点 $i$，已经输入了 $j$ 个字符的最大分数。设 $v$ 为 $i$ 的儿子结点，$f_{v,j+1}=\max(f_{v,j+1},f_{i,j}+val_v)$。
### 代码
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=6e2+5;
int n,k,idx;
string s;
int val[N*2];
struct ACAM{
    int tr[N*2][3],cnt[N*2],nxt[N*2];
    void insert(string s,int id){
        int p=0;
        for(int i=0;i<s.size();i++){
            int c=s[i]-'A';
            if(!tr[p][c]) tr[p][c]=++idx;
            p=tr[p][c];
        }cnt[p]++;
    }
    void build(){
        int que[N],q1=1,q2=0;
        for(int i=0;i<3;i++) if(tr[0][i]) que[++q2]=tr[0][i];
        while(q1<=q2){
            int u=que[q1++];
            for(int i=0;i<3;i++){
                if(!tr[u][i]) tr[u][i]=tr[nxt[u]][i];
                else{
                    que[++q2]=tr[u][i];
                    int v=nxt[u];
                    nxt[tr[u][i]]=tr[v][i];
                }
            }
        }return;
    }void work(){
        for(int i=0;i<=idx;i++){
            for(int j=i;j;j=nxt[j]){
                val[i]+=cnt[j];
            }
        }
    }
}AC;
int f[N][N];
int main(){
    ios::sync_with_stdio(false);
    cin.tie(0),cout.tie(0);
    cin>>n>>k;
    for(int i=1;i<=n;i++){
        cin>>s;
        AC.insert(s,i);
    }
    AC.build();
    AC.work();
    // for(int i=0;i<=idx;i++) cout<<val[i]<<' ';
    for(int j=0;j<=k;j++)
        for(int i=0;i<=idx;i++) f[i][j]=-0x3f;
    f[0][0]=0;
    for(int j=0;j<k;j++){
        for(int i=0;i<=idx;i++){
            for(int g=0;g<3;g++){
                int v=AC.tr[i][g];
                f[v][j+1]=max(f[v][j+1],f[i][j]+val[v]);
            }
        }
    }
    int ans=0;
    for(int i=0;i<=idx;i++) ans=max(ans,f[i][k]);
    cout<<ans;
    return 0;
}
```
