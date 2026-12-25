### Solution

#### 引理

> 字符串中**本质不同**回文子串的个数是 $\mathcal{O}(n)$ 级别的。

在构建 PAM 的过程中，对于每一位考虑到的字符，每次总是会至多新增一个最长的回文串。因此容易证明。


#### 思路
考虑先建出 PAM，存下每种长度的回文串。

我们思考题面中找前缀的过程，可以看成倒过来建 PAM，这样就把后缀转化成了前缀。从所有长度为 $len_2$ 的回文串开始跳 fail，直到找到一个满足条件的长度为 $len_1$ 的点，对所有能取到的右端点取 min 即可。

这个过程显然可以在 fail 树上预处理倍增做到。

由于数据保证随机，每次询问时访问不同长度的所有回文串是可以做到的。时间复杂度 $\mathcal{O}(n \log n)$。

### Code

```cpp
/* ChongYun */
#include<bits/stdc++.h>
#define START_LL 1
using namespace std;
#define start(x) using namespace x
#if START_LL 
#define int long long
#endif
namespace IO{
    inline int read(){
        register int x=0,f=1;
        register char ch=getchar();
        while(ch<'0'||ch>'9'){
            if(ch=='-') f=-1;
            ch=getchar();
        }
        while(ch>='0'&&ch<='9'){
            x=(x<<1)+(x<<3)+(ch^48);
            ch=getchar();
        }
        return x*f;
    }
    inline void write(int x){
    	if(x<0) x=-x,putchar('-'); 
        if(x>9) write(x/10);
        putchar((x%10)^48);
        return ;
    }
}start(IO);
const int N=1e6+5;
int n,q,a[N],fail[N],tot=1;
int len[N],sum[N],son[N][27],nxt[N];
char s[N];
int getfail(int p,int x){
    while(x+len[p]+1>n||s[x+len[p]+1]!=s[x]) p=fail[p];
    return p;
}
struct Edge{ int to,nxt; }w[N<<1];
int hd[N],cnt=0;
void Link(int x,int y){
    w[++cnt]={y,hd[x]};
    hd[x]=cnt;
}
int fa[N][21];
void dfs(int x,int fth){
    fa[x][0]=fth;
    for(int i=1;i<=20;++i) fa[x][i]=fa[fa[x][i-1]][i-1];
    for(int i=hd[x];i!=-1;i=w[i].nxt){
        int y=w[i].to;
        if(y!=fth) dfs(y,x),nxt[x]=min(nxt[x],nxt[y]);
    }
    return ;
}
vector<int> vec[N];
signed main(){
    n=read(); q=read();
    scanf("%s",s+1);
    fail[0]=1,len[1]=-1;
    for(int i=0;i<=n+1;++i) hd[i]=-1;
    Link(0,1),Link(1,0);
    for(int i=n,now=0;i>=1;--i){
        int pos=getfail(now,i),c=s[i]-'a';
        if(!son[pos][c]){
            fail[++tot]=son[getfail(fail[pos],i)][c];
            len[tot]=len[pos]+2,son[pos][c]=tot;
            Link(tot,fail[tot]),Link(fail[tot],tot);
            vec[len[tot]].push_back(tot);
        }
        now=son[pos][c],nxt[now]=i;
    }
    dfs(1,0),dfs(0,1);
    while(q--){
        int x=read(),y=read();
        int ans=n+1;
        for(int u:vec[y]){
            int p=nxt[u];
            for(int i=20;i>=0;--i) if(len[fa[u][i]]>=x) u=fa[u][i];
            if(len[u]==x) ans=min(ans,p);
        }
        write((ans!=n+1?ans:-1)),putchar('\n');
    }
    return 0;
}
```
