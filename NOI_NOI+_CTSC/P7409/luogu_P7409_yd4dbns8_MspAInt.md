[题目传送门](https://www.luogu.com.cn/problem/P7409)

先吐槽一下这个神秘的模数。

看到后缀 lcp 先做后缀排序得到 height 数组 $h$，两个后缀位置 $i,j$ 的 lcp 即为 $\operatorname{lcp}(i,j)=\min_{k=rk_i+1}^{rk_j}h_k$，其中 $rk_i$ 为后缀 $i$ 的排名。

稍加思考，我们将每次询问的集合 $S$ 按后缀排名 $rk$ 排序得到后缀序列 $p$（即 $rk_{p_{i-1}}<rk_{p_i}(1<i\le|S|)$），通过 st 表可以单次常数时间得出**排序后排名相邻后缀的 lcp** 为 $w_i=\operatorname{lcp}(p_{i-1},p_i)$。

这个题和 [\[AHOI2013\]差异](https://www.luogu.com.cn/problem/P4248) 很像，但是变成了集合而非全局询问。

于是类似地，考虑询问的后缀两两之间的 lcp 之和显然为 $\sum_{i=1}^{|S|-1}\sum_{j=i+1}^{|S|}\min_{k=i+1}^{j}w_k$，使用单调栈求出，注意不要算重。

Code:($\Theta(n\log n+m\log m)$)

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=5e5+10,M=20;
const long long mod=23333333333333333;
int n,m,q,sa[N],rk[N],h[N][M],x[N],y[N],c[N],lg[N],w[N],st[N],top,l[N],r[N],p[N];
char s[N];
long long ans;
int query(int x,int y){
    int z=lg[y-x+1]-1;
    return min(h[x][z],h[y-(1<<z)+1][z]);
}
bool cmp(int x,int y){
    return rk[x]<rk[y];
}
signed main(){
    // freopen("P7409_1.in","r",stdin);
    // freopen("P7409.out","w",stdout);
    scanf("%d%d%s",&n,&q,s+1);
    m=1<<7;
    for(int i=1;i<=n;i++)x[i]=s[i],c[x[i]]++;
    for(int i=1;i<=m;i++)c[i]+=c[i-1];
    for(int i=n;i>=1;i--)sa[c[x[i]]--]=i;
    for(int k=1;k<=n;k<<=1){
        int l=0;
        for(int i=n-k+1;i<=n;i++)y[++l]=i;
        for(int i=1;i<=n;i++)if(sa[i]>k)y[++l]=sa[i]-k;
        for(int i=1;i<=m;i++)c[i]=0;
        for(int i=1;i<=n;i++)c[x[i]]++;
        for(int i=1;i<=m;i++)c[i]+=c[i-1];
        for(int i=n;i>=1;i--)sa[c[x[y[i]]]--]=y[i];
        swap(x,y);
        x[sa[1]]=l=1;
        for(int i=2;i<=n;i++)x[sa[i]]=(y[sa[i]]==y[sa[i-1]]&&y[sa[i]+k]==y[sa[i-1]+k])?l:++l;
        if((m=l)==n)break;
    }
    for(int i=1;i<=n;i++)rk[sa[i]]=i;
    for(int i=1,j=0;i<=n;i++){
        if(j)j--;
        while(s[i+j]==s[sa[rk[i]-1]+j])j++;
        h[rk[i]][0]=j;
    }
    for(int i=1;i<=n;i++)lg[i]=lg[i>>1]+1;
    for(int j=1;j<lg[n];j++)
        for(int i=0;i+(1<<j-1)<=n;i++)
            h[i][j]=min(h[i][j-1],h[i+(1<<j-1)][j-1]);
    while(q--){
        int cnt;ans=0;
        scanf("%d",&cnt);
        for(int i=1;i<=cnt;i++)scanf("%d",&p[i]);
        sort(p+1,p+cnt+1);
        cnt=unique(p+1,p+cnt+1)-p-1;
        sort(p+1,p+cnt+1,cmp);
        w[1]=0;
        for(int i=2;i<=cnt;i++)w[i]=query(rk[p[i-1]]+1,rk[p[i]]);
        st[top=0]=0;
        for(int i=1;i<=cnt;i++){
            while(top&&w[st[top]]>w[i])top--;
            l[i]=st[top];
            st[++top]=i;
        }
        st[top=0]=cnt+1;
        for(int i=cnt;i>=1;i--){
            while(top&&w[st[top]]>=w[i])top--;
            r[i]=st[top];
            st[++top]=i;
        }
        for(int i=2;i<=cnt;i++)ans=(ans+1ll*w[i]*(r[i]-i)%mod*(i-l[i])%mod)%mod;
        printf("%lld\n",ans);
    }
    return 0;
}
```
