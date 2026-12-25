[题目传送门](https://www.luogu.com.cn/problem/P3763)

子串是后缀的前缀。

把两个串拼在一起，中间加个特殊分割符（如 `ATCGCCCTA#CTTCA`），设拼接串长度为 $n$，吃藕串长度为 $m$。后缀排序一手，求得 height 数组，这时**你可以用 st 表求出吃藕串任意后缀和基因串任意后缀的 lcp**，这里将后缀位置 $i,j$ 的 lcp 设为 $\operatorname{lcp}(i,j)$，不会求这个的右转学习。

然后你枚举每个后缀位置 $i$，再拿一个 $k=i$，顺着 lcp 往后跳四次，即 $k\gets k+|\operatorname{lcp}(k,n-m+1+k-i)|+1$，显然每次都会跳过一个不同的字符位置，那么贡献的条件就是跳完后 $k>i+m$，即只存在至多三个不同位置。

复杂度 $\Theta(Tn\log n)$，如果你 RE 了记得多测清空。

Code:

```cpp
#include<bits/stdc++.h>
using namespace std;

const int N=2e5+10;
int T,n,m,sa[N],x[N<<1],y[N<<1],rk[N],h[N][20],c[N],lg[N],ans;
char a[N],b[N],s[N];

int query(int l,int r){//ask min l to r of st-table
    if(l>r)swap(l,r);l++;
    int t=lg[r-l+1]-1;
    return min(h[l][t],h[r-(1<<t)+1][t]);
}
void sily(){//SA to a+"#"+b then get st-table of height
    int w=100;
    for(int i=1;i<=n;i++)x[i]=s[i],c[x[i]]++;
    for(int i=1;i<=w;i++)c[i]+=c[i-1];
    for(int i=n;i>=1;i--)sa[c[x[i]]--]=i;
    for(int k=1;k<=n;k<<=1){
        int l=0;
        for(int i=n-k+1;i<=n;i++)y[++l]=i;
        for(int i=1;i<=n;i++)if(sa[i]>k)y[++l]=sa[i]-k;
        for(int i=1;i<=w;i++)c[i]=0;
        for(int i=1;i<=n;i++)c[x[i]]++;
        for(int i=1;i<=w;i++)c[i]+=c[i-1];
        for(int i=n;i>=1;i--)sa[c[x[y[i]]]--]=y[i];
        swap(x,y);
        x[sa[1]]=l=1;
        for(int i=2;i<=n;i++)x[sa[i]]=(y[sa[i]]==y[sa[i-1]]&&y[sa[i]+k]==y[sa[i-1]+k])?l:++l;
        if((w=l)==n)break;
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
}

signed main(){
    scanf("%d",&T);
    while(T--){
        scanf("%s%s",a+1,b+1);n=strlen(a+1);m=strlen(b+1);
        for(int i=1;i<=n;i++)s[i]=a[i];s[n+1]='#';for(int i=1;i<=m;i++)s[n+1+i]=b[i];n=n+m+1;
        sily();
        for(int i=1;i<=n-m-1-m+1;i++){
            int k=i;
            for(int j=1;j<=4&&k<=i+m;j++)k+=query(rk[k],rk[n-m+1+k-i])+1;
            if(k>i+m)ans++;
        }
        printf("%d\n",ans);ans=0;
        memset(sa,0,sizeof(sa));
        memset(rk,0,sizeof(rk));
        memset(c,0,sizeof(c));
    }
    return 0;
}
```

[record](https://www.luogu.com.cn/record/148412526)
