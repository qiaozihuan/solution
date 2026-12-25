### 思路

容易发现一个结论，设最后两个值都等于 $p$，则对于一个数 $a$,若 $\text{popcount}(a)<\text{popcount}(p)$，则 $a$ 一定会分到 OR 那组，若 $\text{popcount}(a)>\text{popcount}(p)$，则 $a$ 一定会分到 AND 那组。

证明比较显然，因为 OR 的 $\text{popcount}$ 单调不降，且 AND 的 $\text{popcount}$ 单调不升。

于是考虑枚举 $\text{popcount}(p)$ 设为 $t$，使用ST表求出当前区间 $\text{popcount}$ 等于 $x$ 的所有数的 OR 和 AND，在做一遍前缀 OR 和后缀 AND 就能求出 $\text{popcount}(a)<t$ 的所有 $a$ 的 OR，和 $\text{popcount}(a)>t$ 的所有 $a$ 的 AND，那么现在只剩下 $\text{popcount}=t$ 的数了，容易发现这些数必须相等，所以把这些数分组的方案只有三种，全部判断一遍即可。

### 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
#define getchar() (p1==p2&&(p2=(p1=buf)+fread(buf,1,1<<21,stdin),p1==p2)?EOF:*p1++)
char buf[1<<23],*p1=buf,*p2=buf;
int read(){int p=0,flg=1;char c=getchar();while(c<'0'||c>'9'){if(c=='-') flg=-1;c=getchar();}while(c>='0'&&c<='9'){p=p*10+c-'0';c=getchar();}return p*flg;}
int n,m,a[100010],OR[31][21][100010],AND[31][21][100010],pre[31],suf[31],cnt[100010][31],lst[100010][31],pcnt[31],scnt[31];
signed main(){
    n=read();m=read();for(int i=0;i<=30;i++) for(int j=1;j<=n;j++) AND[i][0][j]=(1ll<<30)-1;
    for(int i=1;i<=n;i++){
        a[i]=read();memcpy(cnt[i],cnt[i-1],sizeof(cnt[i]));memcpy(lst[i],lst[i-1],sizeof(lst[i]));cnt[i][__builtin_popcount(a[i])]++;lst[i][__builtin_popcount(a[i])]=a[i];
        OR[__builtin_popcount(a[i])][0][i]=AND[__builtin_popcount(a[i])][0][i]=a[i];
    }for(int k=0;k<=30;k++) for(int j=1;j<=20;j++) for(int i=1;i+(1<<j)-1<=n;i++) OR[k][j][i]=OR[k][j-1][i]|OR[k][j-1][i+(1<<j-1)],AND[k][j][i]=AND[k][j-1][i]&AND[k][j-1][i+(1<<j-1)];
    auto qOR=[&](int i,int l,int r){int k=__lg(r-l+1);return OR[i][k][l]|OR[i][k][r-(1<<k)+1];};
    auto qAND=[&](int i,int l,int r){int k=__lg(r-l+1);return AND[i][k][l]&AND[i][k][r-(1<<k)+1];};
    while(m--){
        int l=read(),r=read();
        for(int i=1;i<=30;i++){pre[i]=pre[i-1]|qOR(i-1,l,r);pcnt[i]=pcnt[i-1]+cnt[r][i-1]-cnt[l-1][i-1];}
        suf[30]=(1ll<<30)-1;for(int i=29;~i;i--){suf[i]=suf[i+1]&qAND(i+1,l,r);scnt[i]=scnt[i+1]+cnt[r][i+1]-cnt[l-1][i+1];}
        bool flg=0;for(int i=0;i<=30;i++){
            if(cnt[r][i]-cnt[l-1][i]&&(lst[r][i]^qOR(i,l,r)||lst[r][i]^qAND(i,l,r))) continue;
            flg|=((pre[i]|qOR(i,l,r))==suf[i]&&pcnt[i]+cnt[r][i]-cnt[l-1][i]&&scnt[i])||((pre[i]==(suf[i]&qAND(i,l,r))&&pcnt[i]&&scnt[i]+cnt[r][i]-cnt[l-1][i]));
            if(cnt[r][i]-cnt[l-1][i]>1) flg|=((pre[i]|lst[r][i])==(suf[i]&lst[r][i]));
        }cout<<(flg?"YES\n":"NO\n");
    }
    return 0;
}
```
