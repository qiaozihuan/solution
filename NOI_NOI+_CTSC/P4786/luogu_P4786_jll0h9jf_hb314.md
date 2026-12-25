### 思路

先转化为 $-1,1$ 序列，然后就有一个贪心。

从前往后先找一遍只要前缀和小于零了，就把当前的 $-1$ 删了（我们一定不会删 $1$），再从后往前找一遍。

考虑这个贪心怎么优化，画出前缀和的折线统计图。

注：$a$ 为前缀和数组，$mn_i$ 为前缀最小值，$d$ 为 $a_n$。

![](https://cdn.luogu.com.cn/upload/image_hosting/lsj6j76s.png)

这里的第一遍贪心就是红变蓝，蓝变紫的过程。

我们很容易发现每个点被抬高的距离就是减去前面小于零的前缀和中的最小值（$mn_i$）。

这里每个点被抬高的距离就是 $-mn_i$。

第一次的代价就是 $mn_n$。

![](https://cdn.luogu.com.cn/upload/image_hosting/hujp2sbv.png)

这里的第二遍贪心就是把橙色翻转对其后，再橙变蓝，蓝变紫的过程。

这里每个点被抬高的距离就是 $a_i-d$（自己可以推一下）。

所以每个点被影响的总距离为 $a_i-mn_i-d_2$。

第二次的代价就是最大的 $a_i-mn_i-d_2$。

那么总的代价就是 $a_i-mn_i-d_2-mn_n=a_i-mn_i-(d-mn_n)-mn_n=a_i-mn_i-d$。

因为 $a_i-mn_i$ 的最大值就是可空最大子段和，所以直接线段树就行。

### 代码
```cpp
#include<bits/stdc++.h>
using namespace std;
struct node{
    int l,r,w;
    int ml,mr,mx;
}tr[2000010];
int a[500010],s[500010];
void push_up(int u){
    tr[u].w=tr[2*u].w+tr[2*u+1].w;
    tr[u].ml=max(tr[u*2].w+tr[u*2+1].ml,tr[u*2].ml);
    tr[u].mr=max(tr[u*2+1].w+tr[u*2].mr,tr[u*2+1].mr);
    tr[u].mx=max(max(tr[u*2+1].mx,tr[u*2].mr+tr[u*2+1].ml),tr[u*2].mx);
}
void build(int l,int r,int u){
    tr[u].l=l;tr[u].r=r;
    if(l==r){
        tr[u].w=tr[u].ml=tr[u].mr=tr[u].mx=a[l];
        return;
    }
    int mid=(l+r)/2;
    build(l,mid,2*u);
    build(mid+1,r,2*u+1);
    push_up(u);
}
node query(int u,int l,int r){
    if(l<=tr[u].l&&tr[u].r<=r){
        return tr[u];
    }
    int mid=(tr[u].l+tr[u].r)/2;
    if(mid<l){
        return query(u*2+1,l,r);
    }
    else if(r<=mid){
        return query(u*2,l,r);
    }
    else{
        node x=query(u*2,l,r),y=query(u*2+1,l,r),nw;
        nw.w=x.w+y.w;
        nw.ml=max(x.w+y.ml,x.ml);
        nw.mr=max(y.w+x.mr,y.mr);
        nw.mx=max(max(x.mx,y.mx),x.mr+y.ml); 
        return nw;
    }
}
int main(){
    int n,q;cin>>n; 
    for(int i=1;i<=n;i++){
    	char ch;cin>>ch;
    	if(ch=='C')a[i]=1;
    	else a[i]=-1;
    	s[i]=s[i-1]+a[i];
    }
    build(1,n,1);cin>>q;
    while(q--){
    	int l,r;cin>>l>>r;
    	cout<<max(0,query(1,l,r).mx)-(s[r]-s[l-1])<<"\n";
	}
    return 0;
}
```
