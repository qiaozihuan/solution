[题目传送门](https://www.luogu.com.cn/problem/P14528)

# 题目大意

二维平面上 $n$ 个柱子。位置 $(i,j)$ 有积水，当且仅当水位 $H \ge j$ 且存在 $1 \le L < i < R \le n$ 使得 $\min(h_L,h_R)\ge j$。$q$ 次询问，求 $[l,r]$ 内，水位为 $H$ 时有多少格积水。强制在线。

$1 \le n,q \le 5 \times 10^5,1 \le h_i,H \le 10^9.$

# 思路

先观察特殊性质：$h_1=h_n=10^9,l=1,r=n$.

它保证了水不会流出去。那么只需要考虑有多少 $l \le i \le r$ 使 $h_i \le H$，并将答案累加上 $H-h_i$ 即可。容易想到可以尝试维护 $[l,r]$ 中高度小于等于某个数的柱子个数与其与这个数的差的和。显然的主席树板子。建动态开点可持久化权值线段树，第 $i$ 个版本维护柱子 $[1,i]$ 的权值，将第 $r$ 个版本与第 $l-1$ 个版本作差即可得到 $[l,r]$ 的权值，取 $[1,H]$ 即可。

那么抛去特殊性质。对于 $[l,r]$，若存在 $l \le L < R \le r$ 使得 $h_L,h_R \ge H$，那么 $[L+1,R-1]$ 中的水也不会流出去，直接按上面的方法处理即可。对于 $[l,L]$，使用一下丰富的想象力，柱子加上水位将形成一个从左到右不降的一级一级的阶梯状。当这个阶梯上升时，就是出现了一个比前面所有柱子都高的柱子，使得它后面可以积更高的水。

参考上面，可以尝试维护这个阶梯的轮廓面积，然后减去柱子高度和，就是积水量。使用一个单调栈单调不升储存前面较低的柱子们，若当前柱子 $h_i \ge h_{top}$，则 $top$ 可以跳到 $i$。拿到从 $top$ 跳到下一个的坐标 $i$，并记录这一段的轮廓面积，即 $h_{top} \times (i-top)$，即 $[i,top-1]$。那么就可以从 $l$ 跳到第一个 $l \le L \le r$ 使 $h_L \ge H$。但是这样略慢。使用倍增救场即可。用前缀和拿 $[l,L]$ 的柱子高度和减一下即为积水量。从后往前跳找 $R$ 同理。

那么就可以将 $[l,r]$ 分为三个区间处理：$[l,L],[L+1,R-1],[R,r]$。$[l,L]$ 与 $[R,r]$ 倍增跳台阶，$[L+1,R-1]$ 主席树即可。

有几个需要注意的点：

- 十年 OI 一场空，不开 `long long` 见祖宗。某些用 `int` 计算的地方要加 `1ll*` 转成 `long long`，或者 `#define` 也行。
- 记得清空每次询问的答案，并处理出真实询问。
- 找 $L,R$ 时需注意是否跳到边界。
- 主席树开大点，记得判空结点。

# 代码

```cpp
#include <iostream>
#include <algorithm>
using namespace std;
using ll=long long;
using pil=pair<int,ll>;
inline ll read(){
    ll x=0; int flg=0; char ch=getchar();
    while(ch<'0' || ch>'9'){if(ch=='-') flg=1; ch=getchar();}
    while(ch>='0' && ch<='9') x=(x<<1)+(x<<3)+ch-'0',ch=getchar();
    return flg ? ~(x-1) : x;
}

const int N=5e5+5,inf=1000000000;
int n,q,T,l,r,h;
ll ans,Ans;
int a[N];
ll s[N];
int rt[N];
int stk[N],stp;
int lp[N][24],rp[N][24];
ll lx[N][24],rx[N][24];

class SgT{
    public:
        int update(int rt,int l,int r,ll p){
            t[++top]=t[rt]; rt=top;
            t[rt].cnt++,t[rt].sum+=p;
            if(l==r) return rt;
            int mid=l+r>>1;
            if(p<=mid) t[rt].ls=update(t[rt].ls,l,mid,p);
            else t[rt].rs=update(t[rt].rs,mid+1,r,p);
            return rt;
        }
        pair<int,ll> query(int rt,int l,int r,int ql,int qr){
            if(!rt || ql<=l && r<=qr) return {t[rt].cnt,t[rt].sum};
            pair<int,ll> res={0,0},tp;
            int mid=l+r>>1;
            if(ql<=mid) tp=query(t[rt].ls,l,mid,ql,qr),res.first+=tp.first,res.second+=tp.second;
            if(qr>mid) tp=query(t[rt].rs,mid+1,r,ql,qr),res.first+=tp.first,res.second+=tp.second;
            return res;
        }
    private:
        int top=0;
        struct node{
            int ls,rs;
            int cnt;
            ll sum;
        }t[N<<5];
        void clone(int &rt){
            t[++top]=t[rt];
            rt=top;
        }
}t;

int main(){
    n=read(),q=read(),T=read();
    for(int i=1; i<=n; i++){
		a[i]=s[i]=read(),s[i]+=s[i-1];
        rt[i]=t.update(rt[i-1],1,inf,a[i]);
	}

	// 从前往后跳
    // lp[i][j] 表示从 i 向后跳 2^j 步后的下标，lx 为轮廓和
    stp=0;
    for(int i=1; i<=n; i++){
        while(stp && a[stk[stp]]<=a[i]){
            lx[stk[stp]][0]=1ll*a[stk[stp]]*(i-stk[stp]);
            lp[stk[stp--]][0]=i;
        }
        stk[++stp]=i;
    }
    for(int j=1; j<=20; j++)
        for(int i=1; i<=n; i++)
            lp[i][j]=lp[lp[i][j-1]][j-1],lx[i][j]=lx[lp[i][j-1]][j-1]+lx[i][j-1];
    
	// 从后往前跳
    stp=0;
    for(int i=n; i>=1; i--){
        while(stp && a[stk[stp]]<=a[i]){
            rx[stk[stp]][0]=1ll*a[stk[stp]]*(stk[stp]-i);
            rp[stk[stp--]][0]=i;
        }
        stk[++stp]=i;
    }
    for(int j=1; j<=20; j++)
        for(int i=1; i<=n; i++)
            rp[i][j]=rp[rp[i][j-1]][j-1],rx[i][j]=rx[rp[i][j-1]][j-1]+rx[i][j-1];

    while(q--){
		// 清空！
        l=read()^(T*ans),r=read()^(T*ans),h=read()^(T*ans); ans=0;

        int L=l,R=r;
        // 找到 L 并计算 [l,L] 贡献
        for(int i=20; i>=0; i--)
            if(lp[L][i]!=0 && lp[L][i]<=r && a[lp[L][i]]<=h)
                ans+=lx[L][i],L=lp[L][i]; // 答案累加轮廓
        if(lp[L][0]!=0 && lp[L][0]<=r && a[L]<=h) ans+=lx[L][0],L=lp[L][0];
        ans-=s[L-1]-s[l-1]; // 再减去柱子

        // 同理 [R,r]
        for(int i=20; i>=0; i--)
            if(rp[R][i]!=0 && rp[R][i]>=l && a[rp[R][i]]<=h)
                ans+=rx[R][i],R=rp[R][i]; // 同理
        if(rp[R][0]>=l && a[R]<=h) ans+=rx[R][0],R=rp[R][0];
        ans-=s[r]-s[R];

        if(L+1<=R-1){ // 存在两个 >=h 的柱子，即有中间那一段
            // [L+1,R-1]
            pil x=t.query(rt[R-1],1,inf,1,h);
            pil y=t.query(rt[L],1,inf,1,h);
            ans+=1ll*(x.first-y.first)*h;
            ans-=x.second-y.second;
        }
        Ans^=ans;
    }
    printf("%lld\n",Ans);
    return 0;
}
```
