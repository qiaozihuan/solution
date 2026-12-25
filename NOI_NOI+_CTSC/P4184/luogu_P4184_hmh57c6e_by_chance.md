[Link](https://www.luogu.com.cn/problem/P4184)

记所有喷头的坐标为 $(i,a_i)$。考虑直接从矩形的角度去计数：对于一个左下角在 $(x,y)$，右上角在 $(z,w)$ 的矩形，它要被水覆盖，当且仅当点 $(x,y)$ 被水覆盖，也就是要存在 $i\le x$ 使得 $a_i\le y$。被肥料覆盖同理，需要存在 $i\ge z$ 使得 $a_i\ge w$。

固定 $x$，可以得到 $y$ 的范围是 $[f_x,n-1]$，这里 $f_x=\min_{i\le x}a_i$。固定 $z$，可以得到 $w$ 的范围是 $[1,g_z]$，这里 $g_z=\max_{i\ge z}a_i$。那么枚举 $x,z$，需要满足 $x\lt z,f_x\le y\lt w\le g_z$。额外需要一个限制 $f_x\le g_z$，这可以二分或者双指针求解。记 $h_x=\max_{g_z\ge f_x}z$，则目标式就是

$$\sum_{x=0}^{n-1}\sum_{z=x+1}^{h_x}\sum_{y=f_x}^{g_z}\sum_{w=y+1}^{g_z}1=\sum_{x=0}^{n-1}\sum_{z=x+1}^{h_x}\frac{1}{2}(g_z-f_x)(g_z-f_x+1)$$

把 $x$ 看作常量，后面的式子可以写成 $\sum_{z=L}^{R}(Ag_z^2+Bg_z+C)$，$A,B,C,L,R$ 均与 $z$ 无关，所以只需要维护 $g_z,g_z^2$ 的前缀和，枚举 $x$ 即可求解。如果用双指针求 $h$ 数组的话，复杂度可以做到 $O(n)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=1e5+5,P=1e9+7;
inline void pls(int&a,int b){a+=b;if(a>=P)a-=P;}
int n,b[N],f[N],g[N],s1[N],s2[N],ans;
int main(){
    scanf("%d",&n);
    for(int i=1,x,y;i<=n;i++){
        scanf("%d%d",&x,&y);
        b[x+1]=y;
    }
    f[1]=b[1];g[n]=b[n];
    for(int i=2;i<=n;i++)f[i]=min(b[i],f[i-1]);
    for(int i=n-1;i>=1;i--)g[i]=max(b[i],g[i+1]);
    for(int i=1;i<=n;i++){
        s1[i]=g[i];s2[i]=1ll*g[i]*g[i]%P;
        pls(s1[i],s1[i-1]);pls(s2[i],s2[i-1]);
    }
    for(int x=1;x<n;x++){
        int L=x+1,R=n,pos=x;
        while(L<=R){
            int mid=(L+R)>>1;
            if(g[mid]>=f[x])pos=mid,L=mid+1;
            else R=mid-1;
        }
        pls(ans,(s2[pos]-s2[x]+P)%P);
        pls(ans,1ll*(s1[pos]-s1[x]+P)*(2*P+1-2*f[x])%P);
        pls(ans,(1ll*f[x]*f[x]%P-f[x]+P)*(pos-x)%P);
    }
    ans=1ll*ans*(P+1)/2%P;
    printf("%d\n",ans);
    return 0;
}
```
