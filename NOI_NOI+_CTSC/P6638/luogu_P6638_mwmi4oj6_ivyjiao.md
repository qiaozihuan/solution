$2025/02/07$，wxg 牢狮把这道题加进了【】。

话说这题是真难调，也可能是我太唐了。

答案显然可以表示为 $1\sim r$ 内的点减去 $1\sim l-1$ 的点。

那么答案就是：

$$\sum_{i=1}^{a_i<x} \lfloor\dfrac{x-a_i}{k}\rfloor$$

把 $k$ 拆出来：

$$\lfloor\dfrac 1 k\sum_{i=1}^{a_i<x} x-a_i-(x-a_i)\bmod k\rfloor$$

这个式子有四项，其中前三项都可以拿前缀和预处理 $O(1)$ 做，$a_i<x$ 可以拿排序加上二分做（注意特判 $0$）。

第四项接着拆，得到：

$$\sum_{i=1}^{a_i<x} (x\bmod k-a_i\bmod k+k)\bmod k$$

我们发现只有 $x\bmod k-a_i\bmod k<0$，即 $x\bmod k<a_i\bmod k$ 才要 $+k$，我们拿主席树求出有多少 $a_i\bmod k>x\bmod k$ 就行（求的东西不一样，不能直接粘板子！！！）。

代码：

```cpp
#include<bits/stdc++.h>
#define int long long
#define ls ch[u][0]
#define rs ch[u][1]
using namespace std;
const int N=3e6+1;
int type,n,m,k,p,x,y,a[N],sum[N],sum1[N],l,ch[N][2],b[N],rt[N],lst;
int clone(int u){
    ch[++l][0]=ls;
    ch[l][1]=rs;
    b[l]=b[u];
    return l;
}
int add(int u,int l,int r,int x){
    u=clone(u);
    if(l==r){
    	b[u]++;
    	return u;
    }
    int mid=l+r>>1;
    if(x<=mid) ls=add(ls,l,mid,x);
    else rs=add(rs,mid+1,r,x);
    b[u]=b[ls]+b[rs];
    return u;
}
int query(int u,int l,int r,int x){
    if(l==r) return b[u];
    int mid=l+r>>1;
    if(x<=mid) return query(ls,l,mid,x);
    else return b[ls]+query(rs,mid+1,r,x);
}
int get(int x){
	if(x<a[1]+k) return 0;
	int c=lower_bound(a+1,a+1+n,x)-a-1,cnt=c*x-sum[c];
	cnt-=x%k*c;
	cnt+=sum1[c];
	cnt-=k*(c-query(rt[c],0,k,x%k));
	return cnt/k;
}
signed main(){
	cin>>type>>n>>m>>k;
	if(type) cin>>p;
    for(int i=1;i<=n;i++) cin>>a[i];
    sort(a+1,a+1+n);
    for(int i=1;i<=n;i++){
        sum[i]=sum[i-1]+a[i];
        sum1[i]=sum1[i-1]+a[i]%k;
        rt[i]=add(rt[i-1],0,k,a[i]%k);
    }
    for(int i=1;i<=m;i++){
        cin>>x>>y;
        if(type&&i>1) x=(x+lst-1)%p+1,y=(y+lst-1)%p+1;
        if(x>y) swap(x,y);
        lst=get(y)-get(x-1);
        cout<<lst<<endl;
    }
}
```
