首先对禁用短语建立 AC 自动机，设 $ban_i$ 表示节点 $i$ 是否存在后缀 $x$ 为禁用短语，那么一个从节点 1 开始且不经过任何一个 $ban_i=1$ 的节点的长度为 $L$ 的路径就是一个合法的曲调。

设 $f_{T,i}$ 表示从节点 1 开始且不经过任何一个 $ban_i=1$ 的节点的长度为 $T$ 的结尾为 $i$ 的路径方案数，大力转移即可。

显然这个转移可以用矩阵快速幂加速，时间复杂度 $O((\sum|s|)^3\log n)$，其中 $\sum|s|$ 表示所有禁用短语的长度总和。

```cpp
// qwq
#include <bits/stdc++.h>
using namespace std;
namespace Work{
    typedef long long ll;
    constexpr int N=102;
    constexpr int mo=1e9+7;
    int ch[N][26],fail[N],cnt=1,n,m,ban[N];
    char s[N];
    inline int suf(int x,int y){return x+=y,x>=mo?x-mo:x;}
    struct mat{
        int a[102][102];
        mat(){memset(a,0,sizeof a);}
        mat operator * (mat b){
            mat ret;
            for(int i=1;i<=cnt;i++) for(int j=1;j<=cnt;j++)
                for(int k=1;k<=cnt;k++)
                    ret.a[i][j]=suf(ret.a[i][j],(ll)a[i][k]*b.a[k][j]%mo);
            return ret;
        }
    };
    mat ksm(mat x,int y){
        mat ret;for(int i=1;i<=cnt;i++)ret.a[i][i]=1;
        for(;y;y>>=1,x=x*x)if(y&1)ret=ret*x;return ret;
    }
    void ins(char *s,int len){
        int u=1;
        for(int i=1,c;i<=len;i++,u=ch[u][c])
            !ch[u][c=s[i]-'a']&&(ch[u][c]=++cnt);
        ban[u]=1;
    }
    void build(){
        for(int i=0;i<26;i++)ch[0][i]=1;
        queue<int>q; q.push(1);
        while(!q.empty()){
            int u=q.front();q.pop();ban[u]|=ban[fail[u]];
            for(int i=0;i<26;i++)
                if(!ch[u][i])ch[u][i]=ch[fail[u]][i];
                else fail[ch[u][i]]=ch[fail[u]][i],q.push(ch[u][i]);
        }
    }
    int Main(){
        scanf("%d %d",&n,&m);
        for(int i=1,len;i<=m;i++)
            scanf("%d %s",&len,s+1),ins(s,len);
        build();
        mat a,b;a.a[1][1]=1;
        for(int i=1;i<=cnt;i++)if(!ban[i])
            for(int j=0;j<26;j++)if(!ban[ch[i][j]])
                b.a[i][ch[i][j]]++;
        a=a*ksm(b,n);
        int ans=0;
        for(int i=1;i<=cnt;i++)
            if(!ban[i])ans=suf(ans,a.a[1][i]);
        cout<<ans<<'\n';
        return 0;
    }
}
int main(){
    Work::Main();
    return 0;
}
```
