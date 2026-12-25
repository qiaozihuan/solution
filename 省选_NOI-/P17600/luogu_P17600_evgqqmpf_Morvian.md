## 题解：P17600 「RiOI-8」城ケ崎 ノア
### 题意
给你 $n$ 个区间，将这 $n$ 个区间放入 $n$ 行中，要求不能有不同的区间相交，对于一种放置方案的代价是相邻的行中不同区间相邻的个数，注意是不同区间而不是相邻点数。
### 思路
其实是很明显的贪心，我们可以发现尽量将不相交的区间放到同一行，这样既不会产生代价，还可以空出一行和别的区间分开，这样可以是代价最小化。  
想一下如何找放在同一行的，可以每次去二分左端点，但是有的区间被用过的，这个时候就要往后跳，但是一个一个跳很慢，可以并查集优化一下，这个区间用过了就把他和下一个区间合并。  
然后考虑放置方案以及它的代价，首先多个区间放一行的那种肯定要和别的区间隔开，这样可以保证它不会与其他区间相交，而且是自己产生的空行肯定也是比较优的，所以把那些一行有多个区间的行，隔一行放一行，然后剩下的全是一行只有一个区间的，由于上面空行还会有多余，所以把这些空行插进去即可，然后没有空行隔开的单区间行一定有相邻的点，不然就可以和其他区间合并了。  
至于代价，合并完后总共放 $D$ 行，还剩 $n - D$ 个空行，完全不相交需要 $D - 1$ 行，这里只有 $n - D$ 行，那么就有 $2 \times D - n - 1$ 行相邻，根据前面的贪心，答案就是这个。
### Code
```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
const int N=2e5+5;

int t;
int n;
int h[N];
int belong[N];//每个点属于哪个组
int len[N];//每组的长度
int fa[N];
int vis[N];
int ans[N];
struct node{
    int l,r,id;
}pos[N];

namespace Flower{
    inline int read(){
        int x=0,f=1;char c=getchar();
        while (c<'0'||c>'9') {if (c=='-') f=-1;c=getchar();}
        while (c>='0'&&c<='9') {x=x*10+c-'0';c=getchar();}
        return x*f;
    }
    
    inline void write(int x){
        if (x<0){putchar('-');x=-x;}
        if (x>9) write(x/10);
        putchar(x%10+'0');
        return ;
    }
}using namespace Flower;

inline bool cmp(node a,node b){
    if (a.l==b.l)
        return a.r<b.r;
    return a.l<b.l;
}

inline int find(int x){
    if (fa[x]==x)
        return x;
    return fa[x]=find(fa[x]);
}

signed main(){
    t=read();
    while (t--){
        n=read();
        for (int i=1;i<=n;i++){
            pos[i].l=read(),pos[i].r=read();
            pos[i].id=i;
            h[i]=i;
            fa[i]=i;
            vis[i]=0;
        }
        fa[n+1]=n+1;
        sort(pos+1,pos+n+1,cmp);
        int zu=0;//组数
        for (int i=1;i<=n;i++){
            if (vis[i])
                continue;
            zu++;
            int cnt=1;
            vis[i]=1;
            int j=i;
            fa[j]=find(j+1);
            int mr=pos[i].r;
            belong[j]=zu;
            while (1){
                int l=j+1,r=n;
                int p=0;
                while (l<=r){
                    int mid=(l+r)>>1;
                    //cout <<"cehck111:: "<<mr<<" "<<pos[mid].l<<endl;
                    if (pos[mid].l>mr)
                        r=mid-1,p=mid;
                    else
                        l=mid+1;
                }
                //cout <<"cehck:: "<<mr<<" "<<pos[p].l<<endl;
                //cout <<"check:: "<<j<<" "<<p<<endl<<endl;
                if (!p)
                    break;
                p=find(p);
                if (p>n)
                    break;
                vis[p]=1;
                fa[p]=find(p+1);
                mr=pos[p].r;
                cnt++;
                belong[p]=zu;
                j=p;
            }
            len[zu]=cnt;
        }
        int gs=max(0ll,2*zu-n-1);
        write(gs),puts("");
        int tot=0;
        int now=1;
        for (int i=1;i<=zu;i++)
            if (len[i]>=2)
                tot++;//需要隔一行放的个数
        int rest=zu-tot;//剩下只有一个区间的行数
        for (int i=1;i<=zu;i++)
            if (len[i]>=2)
                h[i]=now,now+=2;
        int st=now;
        int num=max(0ll,n-(2*tot+rest));//还剩多少空行
        int kw=min(num,rest>0?rest-1:rest);
        int tmp=0;
        for (int i=1;i<=zu;i++){
            if (len[i]>=2)
                continue;
            h[i]=st+tmp+min(tmp,kw);
            tmp++;
        }
        for (int i=1;i<=n;i++)
            ans[pos[i].id]=h[belong[i]];
        for (int i=1;i<=n;i++)
            write(ans[i]),printf(" ");
        puts("");
    }
    return 0;
}
//Love Flower
//死亡不是終點 遺忘才是
```
