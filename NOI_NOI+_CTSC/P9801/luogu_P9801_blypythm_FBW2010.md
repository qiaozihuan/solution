[传送门](https://www.luogu.com.cn/problem/P9801)

# 题意

这道题题面坑点巨多，~~也许是这样才紫的~~，这里提醒几点。

+ 骑士实际拜访的顺序是来的时间决定的，而不是预约的顺序。

+ 公主只会等待在他之前到的骑士，包括和她一起来的。

+ 如果上一个骑士没拜访完，下个骑士要等他拜访完。

# 思路

由于公主等待的人数只由到的顺序决定，我们根据到的时间维护一颗线段树，$sum_{l,r}$ 就表示来的时间在 $l,r$ 之间的骑士全部拜访完所需的时间。问了方便合并区间，我们再设 $max_{l,r}$ 为 $l,r$ 之间的骑士全部拜访完后的时间，那么便可以这么 `pushup`：

```
root.sum=lson.sum+rson.sum;
root.max=max(lson.max+rson.sum,lson.max);
```

我们来分析一下。$sum$ 就不用多说了，重点在于 $max$。这就有点像推箱子，如果右边有足够的间隙，那么答案就是上面公式中右边的情况；否则，右边所有的间隙都会被顶满，那就是上面左边的情况。

对于删除，其实和添加是相反的，直接加原来的相反数抵消掉即可。

对于询问，问题就相当于是要求在公主之前到的骑士全部拜访完的时间，这与 `pushup` 一样，我们可以将 `ask` 的返回值设为一个结构体，直接 `pushup` 就可以了。

具体可详见代码。

# 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=1e6+5;
int q; 
struct node{
	int l,r;
	long long sum,max;
}tree[N*4];
struct did{
	int x,v;
}a[N];
void pu(node &k,node x,node y){
	k.sum=x.sum+y.sum;
	k.max=max(x.max+y.sum,y.max);
}
void bui(int k,int l,int r){
	tree[k].l=l;
	tree[k].r=r;
	if(l==r){
		return;
	}
	int mid=(l+r)>>1;
	bui(k*2,l,mid);
	bui(k*2+1,mid+1,r);
}
void cha(int k,int x,int v){
	if(tree[k].l>x||tree[k].r<x)return;
	if(tree[k].l==tree[k].r){
		tree[k].sum+=v;
		tree[k].max=tree[k].l+tree[k].sum;
		return;
	}
	cha(k*2,x,v);
	cha(k*2+1,x,v);
	pu(tree[k],tree[k*2],tree[k*2+1]);
}
node ask(int k,int x,int y){
	if(tree[k].l>y||tree[k].r<x)return {};
	if(tree[k].l>=x&&tree[k].r<=y){
		return tree[k];
	}
	node p;
	pu(p,ask(k*2,x,y),ask(k*2+1,x,y));
	return p;
}
int main(){
	scanf("%d\n",&q);
	bui(1,1,1e6);
	for(int i=1;i<=q;i++){
		char ch;
		int x,y;
		scanf("%c %d",&ch,&x);
		if(ch=='+'){
			scanf(" %d",&y);
			a[i]={x,y};
			cha(1,x,y);
		}
		else if(ch=='-'){
			cha(1,a[x].x,-a[x].v); 
		}
		else{
			printf("%lld\n",max(0ll,ask(1,1,x).max-x));
		}
		scanf("\n");
	} 
	return 0;
}
```
