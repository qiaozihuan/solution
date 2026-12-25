不妨设 $A,B,M$ 同阶，不妨同样记作 $n$。

首先考虑对于一个确定的桅杆序列，怎么确定这个无人机的飞行路线。这个可以考虑从每根桅杆的最上端上的格子出发，向两边延伸，然后对于每一列的所有到达的位置取最高的那一个就是无人机在这一列的位置。

确定了无人机的位置后考虑怎么设计 dp 状态。显然需要对桅杆 dp。不妨考虑保留了哪些桅杆，且保证这些桅杆都是有用的，即至少有一列的最高的位置是这个桅杆贡献的。那么通过这个有用性，不难发现如果两个有用的桅杆中间没有其他的桅杆，那么可以直接计算这两个桅杆中间部分的贡献。如果可以快速计算这个贡献，则考虑 $O(n^2)$ 的 dp 就可以了。

不难发现这个贡献确实很好计算。贡献分为两部分，考虑两个桅杆所影响的位置，显然中间会有一个分界点，这个分界点以左的位置都是左边的桅杆影响的，这个分界点往右的位置都是右边的桅杆影响的，所以只需要把这个分界点求出来就非常简单了。分界点也是好求的，可以考虑二分。

细化一下过程，考虑对桅杆 dp，设 $f_{i}$ 表示到第 $i$ 根桅杆，且这根桅杆被选，之前所产生的最大贡献。考虑贡献函数 $value(i,j)$ 表示 $i,j$ 两根桅杆之间能产生的贡献，则有 $f_i=\max\limits_{j=1}^{i-1}f_j+value(j,i)$。

$value(i,j)$ 的计算可以考虑二分出 $i,j$ 分别影响的位置的分界点，然后先预处理出每个位置往左影响的前缀和和往右影响的前缀和，这样就可以在 $O(\log n)$ 的时间内算出来。

总共的时间复杂度为 $O(n^2\log n)$ 的。
```cpp
#include<bits/stdc++.h>
using namespace std;
#define __MY_TEST__ 0
inline int read()
{
    int re=0,f=1;
    char ch=getchar();
    while(!isdigit(ch)){if(ch=='-') f=-1; ch=getchar();}
    while( isdigit(ch)) re=(re<<3)+(re<<1)+(ch^48),ch=getchar();
    return re*f;
}
const int N=2e3+5;
vector<pair<int,int> >vec[N<<2];
struct node
{
    int x,h;
}flag[N<<2];
struct nodee 
{
    int x,f,h;
}bd[N<<1];
int pos[N<<2],tot,tot1;
int pre[N][N<<2],suf[N][N<<2];
int f[N<<2];
int calc(int x,int h)
{
    int sum=0;
    for(auto xx:vec[x])
    {
        sum+=xx.first*min(xx.second,h);
    }
    return sum;
}
bool cross(int p1,int p2)
{
    int pos1=pos[flag[p1].x],pos2=pos[flag[p2].x];
    if(flag[p2].h<=flag[p1].h-(pos2-pos1)) return 0;
    if(flag[p1].h<=flag[p2].h-(pos2-pos1)) return 0;
    return 1;
}
int get(int p1,int p2)
{
    int l=flag[p1].x,r=flag[p2].x,ans;
    while(l<=r)
    {
        int mid=(l+r)>>1;
        if(flag[p1].h-(pos[mid]-pos[flag[p1].x])<=flag[p2].h-(pos[flag[p2].x]-pos[mid]))
        {
            r=mid-1;
            ans=mid;
        }
        else l=mid+1;
    }
    return suf[p1][ans-flag[p1].x-1]+pre[p2][flag[p2].x-ans];
}
signed main(){
#if __MY_TEST__
    freopen(".in","r",stdin);
    freopen(".out","w",stdout);
#endif
    ios::sync_with_stdio(0);
    cin.tie(0);cout.tie(0);
    int A=read(),B=read(),M=read();
    for(int i=1;i<=A;i++)
    {
        int x=read(),f=read(),h=read();
        bd[++tot1]=(nodee){x,f,h};
        pos[++tot]=x;
    }
    for(int i=1;i<=B;i++)
    {
        int x=read(),f=read(),h=read();
        bd[++tot1]=(nodee){x,-f,h};
        pos[++tot]=x;
    }
    for(int i=1;i<=M;i++)
    {
        pos[++tot]=flag[i].x=read(),flag[i].h=read();
    }
    sort(pos+1,pos+tot+1);
    tot=unique(pos+1,pos+tot+1)-pos-1;
    for(int i=1;i<=tot1;i++)
    {
        vec[lower_bound(pos+1,pos+tot+1,bd[i].x)-pos].emplace_back(bd[i].f,bd[i].h);
    }
    for(int i=1;i<=M;i++) flag[i].x=lower_bound(pos+1,pos+tot+1,flag[i].x)-pos;
    sort(flag+1,flag+M+1,[&](node x,node y){return x.x<y.x;});
    for(int i=1;i<=M;i++)
    {
        for(int j=flag[i].x-1;j;j--)
        {
            int x=pos[flag[i].x]-pos[j],xx=flag[i].x-j;
            pre[i][xx]=pre[i][xx-1]+calc(j,max(flag[i].h-x,0));
        }
        for(int j=flag[i].x+1;j<=tot;j++)
        {
            int x=pos[j]-pos[flag[i].x],xx=j-flag[i].x;
            suf[i][xx]=suf[i][xx-1]+calc(j,max(flag[i].h-x,0));
        }
    }
    for(int i=1;i<=M;i++) f[i]=pre[i][flag[i].x-1];
    for(int i=1;i<=M;i++)
    {
        for(int j=1;j<i;j++)
        {
            if(cross(j,i)) f[i]=max(f[i],f[j]+get(j,i)+calc(flag[j].x,flag[j].h));
        }
    }
    int ans=0;
    for(int i=1;i<=M;i++)
    {
        int tmp=f[i]+calc(flag[i].x,flag[i].h)+suf[i][tot-flag[i].x];
        ans=max(ans,tmp);
    }
    // for(int i=1;i<=M;i++) ans=max(ans,suf[i][tot-flag[i].x]);
    cout<<ans<<endl;
}
```
