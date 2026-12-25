本题被无量出题人搬到了省选模拟 T1，场上怒写 $2.5$ 小时导致后面没时间打萌萌 T2，$100+25+25$ 遗憾离场。写题解纪念之。

## solution

阅读题面不难发现当保证多个展销不会在同一天举办时，这道题目就变成了一个非常经典的 SGT 优化 dp。也就是 [AT_abc353_g](https://www.luogu.com.cn/problem/AT_abc353_g)。


我们考虑一个比较好写出来的 $n^2$ dp。

我们设 $f_i$ 表示参加第 $i$ 个展销会会获得的最大收益。方程就很好写出来了：

$$f_i=\max \{ f_j-cost_{j,i} \}$$

其中 $cost_{i,j}$ 表示从 $i$ 到 $j$ 多要花费的价值。

显然这个式子拆开后直接求前后缀 $\max$ 即可。

随便 SGT/BIT 维护一下就可以了。

现在我们来考虑存在多个展销会在同一天的情况。

一个显然的结论就是我们选择参加的展销会必定是连续的一段区间，所以我必定最多只走连续的一趟顺流路线和逆流路线。

因为我们可以发现，如果我参加的展销会 $i$ 和展销会 $j$，满足 $L_i<L_j$，那么对于所有 $L_i<L_k<L_j$ 的展销会 $k$ 也必然参加。

令 $f_i$ 表示参加展销会 $i$ 且 $i$ 之前本日不参加展销会的最大获利，$f_{U_i}$ 表示对于与 $i$ 同一天内的展销会只考虑逆流参加时的最大获利，$f_{D_i}$ 表示对于与 $i$ 同一天内的展销会只考虑顺流参加时的最大获利。

对于 $f_{U_i}$ 有转移：

$$f_{U_i} = \max {f_i , f_{i+1} + cost_{i+1,i}}$$

对于 $f_{D_i}$ 有转移：

$$f_i = \max {f_i , f_{i-1} + cost_{i-1,i}}$$

时间复杂度 $O(n \log n)$。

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
const int N=5e5+5,INF=-INT_MAX;
struct node{
    int day,x,w;
    bool operator <(const node &b)const{
    	if(day==b.day)return x<b.x;
    	else return day<b.day;
    }
}a[N];
int f[N],tmp[N],tmp2[N];    
int MXu,MXd,n,u,d,s,maxn;
struct SGT{
	struct tr{
	    int maxu,maxd;
	}t[N<<2];
	int ls(int p){return p<<1;}
	int rs(int p){return p<<1|1;}
	void pushup(int p){
	    t[p].maxd=max(t[ls(p)].maxd,t[rs(p)].maxd);
	    t[p].maxu=max(t[ls(p)].maxu,t[rs(p)].maxu);
	}
	void build(int l,int r,int p){
	    if(l==r){t[p].maxd=t[p].maxu=INF;return;}
	    int mid=(l+r)>>1;
	    build(l,mid,ls(p));build(mid+1,r,rs(p));
	    pushup(p);
	}
	void update(int pp,int l,int r,int p){
	    if(l==r){
	        t[p].maxd=f[pp]+a[pp].x*d;    
			t[p].maxu=f[pp]-a[pp].x*u;
	        return;
	    }
	    int mid=(l+r)>>1;
	    if(a[pp].x<=mid)update(pp,l,mid,ls(p));
	    else update(pp,mid+1,r,rs(p));
	    pushup(p);
	}
	void query(int L,int R,int l,int r,int p){
	    if(L<=l&&r<=R){
	        MXd=max(t[p].maxd,MXd);
			MXu=max(t[p].maxu,MXu);
	        return;
	    }
	    int mid=(l+r)>>1;
	    if(L<=mid)query(L,R,l,mid,ls(p));
	    if(R>mid)query(L,R,mid+1,r,rs(p));
	}	
}sgt;
signed main(){
	// freopen("salesman.in","r",stdin);
	// freopen("salesman.out","w",stdout);
    n=read(),u=read(),d=read(),s=read();
    a[1]={0,s,0};n++;
    for(int i=2;i<=n;i++){
    	a[i]={read(),read(),read()};
        maxn=max(maxn,a[i].x);
    }
    sort(a+1,a+n+1);n++;
    a[n]={a[n-1].day+1,s,0};
    maxn=max(maxn,s);
    sgt.build(1,maxn,1);    
    sgt.update(1,1,maxn,1);
    for(int i=2,j;i<=n;i=j+1){
        for(j=i;a[j].day==a[i].day;j++){
            f[j]=INF;
            MXu=INF;sgt.query(a[j].x,maxn,1,maxn,1);
            f[j]=max(f[j],MXu+a[j].x*u);
            MXd=INF;sgt.query(1,a[j].x,1,maxn,1);
            f[j]=max(f[j],MXd-a[j].x*d);
            f[j]+=a[j].w;
        }
		j--;tmp[i]=f[i];tmp2[j]=f[j];
        for(int k=i+1;k<=j;k++){
        	tmp[k]=max(f[k],tmp[k-1]-(a[k].x-a[k-1].x)*d+a[k].w);
		}
        for(int k=j-1;k>=i;k--){
        	tmp2[k]=max(f[k],tmp2[k+1]-(a[k+1].x-a[k].x)*u+a[k].w);
		}
        for(int k=i;k<=j;k++){
            f[k]=max(f[k],max(tmp[k],tmp2[k]));
            sgt.update(k,1,maxn,1);
        }
    }
    cout<<f[n];
    return 0;
}
```
