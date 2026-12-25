被可爱出题人搬到了省选模拟赛中作为 T1 来当作脑筋急转弯，成功签到，写题解纪念之。

### solution

首先先将题面里的伪代码实现。

随机几组数据后，仔细观察。

我们不难发现，这个 `sort` 的交换次数并不会太多。最多只会交换 $O(n \log n)$ 次。

证明如下：

我们令 $F(n)$ 表示交换次数，那么有：

$$F(n)=F(x)+F(n-x)+\min(x,n-x)$$ 

其中 $x$ 表示两段的大小。

直接模拟显然会被卡到 $O(n^2)$。

思考如何降低时间复杂度，发现瓶颈在于寻找要进行交换的 $l$ 和 $r$。

那么接下来只要快速模拟这个交换的过程，保证分治的时候只和短的那边复杂度相关即可。

一个比较暴力也好想的做法就是用线段树维护区间最值，快速找到下一个元素。

时间复杂度 $O(n \log^2 n)$。


当然也有启发式合并做法可以做到 $\dfrac{n \log^2 n}{\log \log n}$。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
inline int read(){
    int s=0,w=1;
    char ch=getchar();
    while(ch<'0'||ch>'9'){if(ch=='-')w=-1;ch=getchar();}
    while(ch>='0'&&ch<='9')s=s*10+ch-'0',ch=getchar();
    return s*w;
}
inline void out(int x){
    if(x==0){putchar('0');return;}
    int len=0,k1=x,c[10005];
    if(k1<0)k1=-k1,putchar('-');
    while(k1)c[len++]=k1%10+'0',k1/=10;
    while(len--)putchar(c[len]);
}
const int N=5e5+5;
int a[N],n,cnt;
struct SGT{
	int mx[N<<2],mn[N<<2];
	int ls(int p){return p<<1;}
	int rs(int p){return p<<1|1;}
	void push_up(int p){
        mx[p]=max(mx[ls(p)],mx[rs(p)]);
        mn[p]=min(mn[ls(p)],mn[rs(p)]);
    }
	void build(int p,int pl,int pr){
		if(pl==pr){mn[p]=mx[p]=a[pl];return;}
		int mid=pl+pr>>1;
		build(ls(p),pl,mid);
		build(rs(p),mid+1,pr);
		push_up(p);
	}
	void upd(int pos,int p,int pl,int pr,int d){
		if(pl==pr){mx[p]=mn[p]=d;return;}
		int mid=pl+pr>>1;
		if(pos<=mid)upd(pos,ls(p),pl,mid,d);
		else upd(pos,rs(p),mid+1,pr,d);
		push_up(p);
	}
    int queryl(int pivot,int p,int pl,int pr,bool flag){
        if(pl==pr)return pl;
        int mid=pl+pr>>1;
        if((!flag&&mx[ls(p)]>=pivot)||flag&&mx[ls(p)]>pivot)return queryl(pivot,ls(p),pl,mid,flag);
        else return queryl(pivot,rs(p),mid+1,pr,flag);
    }
    int queryr(int pivot,int p,int pl,int pr,bool flag){
        if(pl==pr)return pl;
        int mid=pl+pr>>1;
        if((!flag&&mn[rs(p)]<=pivot)||flag&&mn[rs(p)]<pivot)return queryr(pivot,rs(p),mid+1,pr,flag);
        else return queryr(pivot,ls(p),pl,mid,flag);
    }
}sgt;
struct SORT{
    int partition(int l,int r){
        int pivot=a[l+r>>1];
        bool flagl=0,flagr=0;
        while(1){
            l=sgt.queryl(pivot,1,1,n,flagl);
            r=sgt.queryr(pivot,1,1,n,flagr);
            // cout<<l<<" "<<r<<"\n";
            // cout<<i<<" "<<j<<"\n";
            // cout<<a[i]<<" "<<a[j]<<"\n";
            if(l>=r)return r;
            swap(a[l],a[r]);cnt++;
            if(a[l]==pivot)flagl=1;
            if(a[r]==pivot)flagr=1;
            sgt.upd(l,1,1,n,a[l]);
            sgt.upd(r,1,1,n,a[r]);
            // cout<<"SGT: \n";
            // for(int i=1;i<=n;i++)cout<<sgt.mx[i]<<" "<<sgt.mn[i]<<"\n";
            // if(cnt>5)exit(0);
        }
    }
    void q_sort(int l,int r){
        if(l>=1&&r>=1&&l<r){
            int p=partition(l,r);
            q_sort(l,p),q_sort(p+1,r);
        }
    }
}msort;
signed main(){
    // freopen("sugoi.in","r",stdin);
    // freopen("sugoi.out","w",stdout);
    int t=read();
    while(t--){
        n=read();cnt=0;
        for(int i=1;i<=n;i++)a[i]=read();
        sgt.build(1,1,n);
        msort.q_sort(1,n);cout<<cnt<<"\n";
    }
    return 0;
}	
```
