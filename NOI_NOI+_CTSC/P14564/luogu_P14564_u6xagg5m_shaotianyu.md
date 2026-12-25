### 题意

给定一个 $n$ 个点的圆环，$m$ 个时刻，每个时刻在某位置会出现至多两个音符。人有两只手，一开始一只手在 $1$ 一只手在 $n$，移动一只手到相邻位置代价 $1$。要求打到所有音符，求最小代价。

$n,m \le 3 \times 10^5$。

### 分析

对两个位置，移动的代价是可以 $O(1)$ 算的，设其为 $d(i,j)=\min (|i-j|,n-|i-j|)$。

对于一个时刻，如果有俩音符，那么两只手必然都在音符上。如果只有一个，那么有一个在音符上，另外一个随便。如果没有音符，直接跳过这个时刻即可。

可以设一个朴素的 dp 状态为 $f_{i,j}$ 表示时刻 $i$，一只手在 $j$，我们称其为自由手；另一只手在 $y_i$，称其为固定手。这个状态下，最小代价。

如果该时刻有一个音符，有转移：

$$
f_{i,j}=f_{i-1,j}+d(y_{i-1},y_i) \\ f_{i,y_{i-1}}=\min_{j=1}^n f_{i-1,j}+d(y_i,j)
$$

原因是既可以选择移动上一轮自由手，又可以移动上一轮的固定手。

直接做，是 $O(n^2)$ 的，考虑优化。

对于式子一，看上去比较好做，即全局区间加。

对于式子二，先拆一下 $d$ 得到：

$$
d(i,j)=\begin{cases} \min(i-j,n-i+j) & i>j\\ \min(j-i,n-j+i) &i \le j \end{cases}
$$

带回去得到（记 $a=y_i$，$H=\lfloor \frac{n}{2} \rfloor$）：

$$
f_{i,y_{i-1}}=\min \begin{cases} \min (f_{i-1,j}+j+n-y_i) & y_i-\frac{n}{2}>j \\ \min (f_{i-1,j}-j+y_i )& y_i \ge j \ge y_i-\frac{n}{2} \\ \min ( f_{i-1,j}+j-y_i) & y_i<j \le y_i+\frac{n}{2} \\ \min (f_{i-1,j}-j+n+y_i )& y_i+\frac{n}{2}<j \end{cases}
$$

于是对于目标的 $y_{i-1}$，可把来源的 $j$ 分为四类查询。以上，用三棵线段树，分别维护 $f_j,f_j-j,f_j+j$ 即可做到。

若把上式对任意目标位置 $a$ 写成函数形式，即

$$
\mathrm{calc}(a)=\min \begin{cases} \min\limits_{j\in[1,,a-H-1]} (f_{i-1,j}+j)+n-a \\ \min\limits_{j\in[a-H,,a]} (f_{i-1,j}-j)+a \\ \min\limits_{j\in[a+1,,a+H]} (f_{i-1,j}+j)-a \\ \min\limits_{j\in[a+H+1,,n]} (f_{i-1,j}-j)+n+a \end{cases}
$$

则式子二就是 $f_{i,y_{i-1}}=\mathrm{calc}(y_{i-1})$，四段区间恰好不重不漏地覆盖 $[1,n]$。

如果该时刻 $i$ 有两个音符，钦定一个是 $y_i$，另一个是 $u$。那么当前状态只能是另一只手在 $y_i$，一只手在 $u$。于是只保留：

$$
f_{i,u}=\min \begin{cases} d(y_{i-1},y_i)+\mathrm{calc}(u) \\d(y_{i-1},u)+\mathrm{calc}(y_i) \end{cases}
$$

其中 $\mathrm{calc}(\cdot)$ 按上式四路查询，且用的是旧的 $f_{i-1,j}$；这个时刻不做式子一的全局加（自由手已被强制移到 $u$）。其他状态设为不可达，区间赋值正无穷即可。

由于 $f_{i,u}$ 的表达式对 $y_i,u$ 对称，钦定谁做固定手只影响状态命名，不影响答案。

故线段树要能实现区间加、区间赋值、区间查询最小，参考：[洛谷 P1253 扶苏的问题](https://www.luogu.com.cn/problem/P1253)。

时间复杂度 $O(m \log n)$，带巨大常数，可能要卡卡。

### 代码

:::warning[警告]{open}
本代码常数巨大，通过比较[极限](https://www.luogu.com.cn/record/312168396)，仅供参考！
:::

```cpp
#include <bits/stdc++.h>
#define rep(i,a,b) for(int i=(a);i<=(b);i++)
#define per(i,a,b) for(int i=(a);i>=(b);i--)
#define int long long
#define lson id<<1
#define rson id<<1|1
#define mid (l+r)/2
using namespace std;
const int N=3e5+20,inf=1e15;

int n,m;
int t[3][N<<2],lz1[3][N<<2],lz2[3][N<<2];

void build(int k,int id,int l,int r,int c){
    lz2[k][id]=-1;
    if(l==r){
        if(l==1){
            if(c==0)t[k][id]=0;
            else if(c==1)t[k][id]=-1;
            else t[k][id]=1;
        }
		else t[k][id]=inf;
        return;
    }
    build(k,lson,l,mid,c),build(k,rson,mid+1,r,c);
    t[k][id]=min(t[k][lson],t[k][rson]);
}

void apply_set(int k,int id,int x){
    t[k][id]=x,lz2[k][id]=x,lz1[k][id]=0;
}

void apply_add(int k,int id,int x){
    t[k][id]+=x,lz1[k][id]+=x;
}

void pushdown(int k,int id){
    if(lz2[k][id]!=-1){
        apply_set(k,lson,lz2[k][id]),apply_set(k,rson,lz2[k][id]);
        lz2[k][id]=-1;
    }
    if(lz1[k][id]!=0){
        apply_add(k,lson,lz1[k][id]),apply_add(k,rson,lz1[k][id]);
        lz1[k][id]=0;
    }
}

void modify_add(int k,int id,int l,int r,int ql,int qr,int x){
    if(ql>qr) return;
    if(ql<=l&&r<=qr){
        apply_add(k,id,x);
        return;
    }
    pushdown(k,id);
    if(ql<=mid) modify_add(k,lson,l,mid,ql,qr,x);
    if(mid+1<=qr) modify_add(k,rson,mid+1,r,ql,qr,x);
    t[k][id]=min(t[k][lson],t[k][rson]);
}

void modify_set(int k,int id,int l,int r,int ql,int qr,int x){
    if(ql>qr) return;
    if(ql<=l&&r<=qr){
        apply_set(k,id,x);
        return;
    }
    pushdown(k,id);
    if(ql<=mid) modify_set(k,lson,l,mid,ql,qr,x);
    if(mid+1<=qr) modify_set(k,rson,mid+1,r,ql,qr,x);
    t[k][id]=min(t[k][lson],t[k][rson]);
}

int query(int k,int id,int l,int r,int ql,int qr){
    if(ql>qr) return inf;
    if(ql<1) ql=1;
    if(qr>n) qr=n;
    if(ql>qr) return inf;
    if(ql<=l&&r<=qr) return t[k][id];
    pushdown(k,id);
    int res=inf;
    if(ql<=mid) res=min(res,query(k,lson,l,mid,ql,qr));
    if(mid+1<=qr) res=min(res,query(k,rson,mid+1,r,ql,qr));
    return res;
}

int dis(int x,int y){
    return min(abs(x-y),n-abs(x-y));
}

int solve(int a){
    int res=inf; 
	res=min(res,query(1,1,1,n,max(1LL,a-n/2),a)+a);
    res=min(res,query(2,1,1,n,a,min(n,a+n/2))-a);
    res=min(res,query(2,1,1,n,1,a-n/2-1)+n-a);
    res=min(res,query(1,1,1,n,a+n/2+1,n)+n+a);
    return res;
}

void setp(int p,int val){
    modify_set(0,1,1,n,p,p,val);
    modify_set(1,1,1,n,p,p,val-p);
    modify_set(2,1,1,n,p,p,val+p);
}

struct note{
    int x,y;
}q[N];

int read(){
	int s=0,f=1;
	char c=getchar();
	while(c<'0'||c>'9'){
		if(c=='-') f=-1;
		c=getchar();
	}
	while(c>='0'&&c<='9'){
		s=s*10+c-'0';
		c=getchar();
	}
	return s;
}

signed main(){
    read();n=read();m=read();
    rep(i,1,m) q[i].x=read(),q[i].y=read();
    sort(q+1,q+m+1,[](note A,note B){return A.x<B.x;});
    rep(k,0,2) build(k,1,1,n,k);
    int pre=n,i=1;
    while(i<=m){
        if(i+1<=m&&q[i+1].x==q[i].x){
            int a=q[i].y,b=q[i+1].y;
            int A=solve(a),B=solve(b);
            int val=min(dis(pre,a)+B,dis(pre,b)+A);
            rep(k,0,2) modify_set(k,1,1,n,1,n,inf);
            setp(a,val);
            pre=b,i+=2;
        }
		else{
            int a=q[i].y,d=dis(pre,a);
            int best=solve(a);
            rep(k,0,2) modify_add(k,1,1,n,1,n,d);
            int old=query(0,1,1,n,pre,pre);
            int nw=min(old,best);
            setp(pre,nw);
            pre=a,i+=1;
        }
    }
    cout<<query(0,1,1,n,1,n)<<"\n";
    return 0;
}
```
