自身感觉优化和算法相对都比第四、五题简单些，但也有较大难度，花掉了大部分时间。

## 题意

给定一个长度为 $n$ 的整数序列 $a$，求出：

$$
\bigoplus\limits_{l=1}^{n}\bigoplus\limits_{r=l}^{n}\operatorname{mex}(l,r)
$$

$\bigoplus$ 表示求异或和，$\operatorname{mex}(l,r)$ 表示在 $a_l,a_{l+1},...,a_r$ 中未出现的最小非负整数。

## 思路

### 区间 $\operatorname{mex}$

与 [P4137 Rmq Problem / mex](https://www.luogu.com.cn/problem/P4137) 求法一样，对于固定左端点 $l$，考虑右端点 $r \geq l$。区间 $[l,r]$ 的 $\operatorname{mex}$ 即为最小的 $x$，满足 $x$ 在版本 $r$ 中最后出现位置 $<l$。

看到“版本”可以很快速想到可持久化线段树维护。

### 统计每个 $\operatorname{mex}$ 出现次数的奇偶性

对于固定的 $l$，若想知道对于每个 $x$ 有多少 $r$ 使得 $\operatorname{mex}(l,r)=x$。

随着 $r$ 增大，每个值最后出现位置单调递增。对于每个 $x$，使得 $\operatorname{mex}(l,r)=x$ 的 $r$ 形成一个连续的区间。

### 函数逻辑

`calc` 函数主要在可持久化线段树上，动态缩小，把右端点取值切分成若干段，每段 $\operatorname{mex}$ 值相同，再根据每段长奇偶性决定是否统计进最终答案。

当没有值能满足条件，不产生贡献时直接返回。

批量处理空节点，整个值域都没出现过时，最小值就是 $\operatorname{mex}$，再用奇偶决定是否统计进答案。

### 优化

当子树内所有值最后出现位置都大于等于最小标记，直接剪枝，不做处理。

可持久化最好动态分配内存，防止内存分配问题失分。

优化后时间复杂度为 $O(n \log n)$。

## 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
long long n,q,rt[10000001],t,ans=0;
struct node{
	long long lson;
	long long rson;
	long long mina;
};
vector<node> tree;
void push(long long id){
	tree[id].mina = min(tree[tree[id].lson].mina,tree[tree[id].rson].mina);
}
void insert(long long& now,long long id,long long l,long long r,long long x,long long s){
	t++;
	now = t;
	tree[now] = tree[id];
	if(l==r){
		tree[now].mina = s;
		return ;
	}
	long long mid=(l+r)>>1;
	if(x<=mid){
		insert(tree[now].lson,tree[id].lson,l,mid,x,s);
	}
	else{
		insert(tree[now].rson,tree[id].rson,mid+1,r,x,s);
	}
	push(now);
}
long long calc(long long now,long long l,long long r,long long& minn){
	if(minn==0){
		return 0;
	}
	if(now==0){
		long long it=0;
		if(minn&1) it=l;
		minn = 0;
		return it;
	}
	if(tree[now].mina>=minn){
		return 0;
	}
	if(l==r){
		long long last=tree[now].mina,cnt=minn-last,tot=0;
		if(cnt&1){
			tot = l;
		}
		minn = last;
		return tot;
	}
	long long mid=(l+r)>>1,tot=0;
	if(tree[tree[now].lson].mina<minn){
		tot ^= calc(tree[now].lson,l,mid,minn);
	}
	if(minn==0){
		return tot;
	}
	if(tree[tree[now].rson].mina<minn){
		tot ^= calc(tree[now].rson,mid+1,r,minn);
	}
	return tot;
}
inline long long read(){
	long long n=0,f=1;
	char ch=getchar_unlocked();
	while(ch<'0' || ch>'9'){
		if(ch=='-'){
			f = -1;
		}
		ch = getchar_unlocked();
	}
	while(ch>='0' && ch<='9'){
		n = n*10+int(ch-'0');
		ch = getchar_unlocked();
	}
	return n*f;
}
int main(){
	
	n = read();
    long long v=n+1,d=0;
    while((1ll<<d)<(v+1)){
        d++;
    }
    tree.resize(n*(d+2)+5);
	for(long long i=1;i<=n;i++){
		long long x;
		x = read();
        if(x>v){
            x = v;
        }
		insert(rt[i],rt[i-1],0,v,x,i);
	}
	for(long long i=1;i<=n;i++){
		long long j=i;
		ans ^= calc(rt[i],0,v,j);
	}
	printf("%ld",ans);
	
	return 0;
}
```

严禁抄袭。

管理员辛苦！
