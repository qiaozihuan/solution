# 解题

首先对已有的内容建立一个 SAM，把想要的内容（$T$ 串）放在上面跑。

由于字符串可以使用无限次，且保证有解，那么对于 $T$ 的每一个前缀，所需要的操作次数随前缀长度单调不增：若存在 $i<j\land res_i>res_j$，那么把匹配 $[l,j]$ 的一段修改为 $[l,i]$ 即可，故不存在该情况。

则可以在转移的时候维护 $T$ 的当前前缀能匹配到的最长后缀长度，做一个简单的 DP 转移即可。由于单调性，只用考虑一个单点的转移即可。

# 实现

建立 SAM 的时间复杂度可以做到 $O(n)$，空间 $O(n|\Sigma|)$，其中 $|\Sigma|=26$ 为字符集大小。匹配和 DP 部分时空复杂度均为线性。

总时间复杂度 $O(n)$，总空间复杂度 $O(n|\Sigma|)$，使用哈希表实现 SAM 可以做到线性时空。

:::info[code]
```cpp
#include<bits/stdc++.h>
using namespace std;//判了 EOF
#define gc() (rp1==rp2&&(rp2=(rp1=buf)+fread(buf,1,IO,stdin))==rp1?EOF:*rp1++)

const int IO=1<<17,N=100005;
char buf[IO+1],*rp1,*rp2;
int n,m,s0,nqcnt,len[N],fa[N],dp[N];

struct node{
    int ch[26],to;
    inline void Copy(const node &f){
        for(int t=f.to,x;t;t^=1<<x){
            x=__builtin_ctz(t),ch[x]=f.ch[x];
        }to=f.to;//这里如果直接复制时间复杂度会带字符集
    }
}AM[N];

inline void extend(int np,int c){
    int p=np==1?s0:np-1;
    for(len[np]=len[p]+1;!AM[p].ch[c];p=fa[p]){
        AM[p].ch[c]=np,AM[p].to|=1<<c;
    }
    if(p==0) return fa[np]=s0,void();
    int q=AM[p].ch[c],nq;
    if(len[q]==len[p]+1) return fa[np]=q,void();
    AM[nq=++nqcnt].Copy(AM[q]),fa[nq]=fa[q];
    len[nq]=len[p]+1,fa[np]=fa[q]=nq;
    for(;AM[p].ch[c]==q;p=fa[p]) AM[p].ch[c]=nq;
}

inline void cmin(int &a,int b){(a>b)&&(a=b);}

int main(){
    scanf("%d%d",&n,&m);char c=gc();
    fa[s0=n<<1]=0,len[0]=-1,nqcnt=n;
    for(int i=0;i<26;i++) AM[0].ch[i]=s0;
    for(int i=1;i<=n;i++){
        while(!isupper(c)) c=gc();
        extend(i,c-'A'),c=gc();
    }
    for(int i=1,p=1,maxn=0,v;i<=m;i++){//maxn 即表示能匹配的最长后缀长度
        while(!isupper(c)) c=gc();
        for(v=c-'A',c=gc();!AM[p].ch[v];p=fa[p]);
        cmin(maxn,len[p]),p=AM[p].ch[v],maxn++;
        dp[i]=dp[i-maxn]+1;
    }
    printf("%d",dp[m]);
    return 0;
}
```
:::
