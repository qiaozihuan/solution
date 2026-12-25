线段树维护每个数字出现的次数。

### 2026.8.16 修改了代码的一处笔误

需要注意 merge 操作的根的处理。

### $1$ 操作，线段树合并

线段树合并，顾名思义就是合并两颗线段树的信息，相应位置相加，如：

![](https://ts1.tc.mm.bing.net/th/id/OIP-C.cOpKg3f8XuMQIs2ohrn5MgHaB5?rs=1&pid=ImgDetMain&o=7&rm=3)

这是一个暴力从根递归合并的算法，递归返回值为合并后的根节点：

1. $p$ 或 $q$ 为空，此时返回非空节点。

2. $p$ 和 $q$ 均为叶子，此时合并信息，返回 $p$。

3. 否则，左儿子 $ls_p$ 由 $ls_p$ 与 $ls_q$ 合并而来，右儿子同理，返回 $p$。

一般合并动态开点线段树：

```cpp
int merge(int p,int q,int l,int r){
  if(!p||!q)return p+q;
  if(l==r){
    //更新节点信息
    return p; 
  }
  ls[p]=merge(ls[p],ls[q],l,md);
  rs[p]=merge(rs[p],rs[q],md+1,r);
  up(p);
  return p;
}	
```

有时候还是要 down 的，有时候也不用 up。

时间复杂度 $O(m\log_2 n)$（$m$ 为插入次数），空间复杂度 $O(n\log_2 n)$。

::::info[简单证明时间复杂度]
合并的过程遍历到的点数为两颗线段树的重叠节点与不重叠节点。

- 对于重叠节点，每次合并后等价于删一个点，所以总时间复杂度不超过初始所有线段树的总点数。

- 对于不重叠的点，遍历到的点至多是前者的两倍，所以总时间复杂度与重叠节点类似。

所以可以认为，线段树合并的复杂度为初始没有合并的总点数，需要使用动态开点保证时间复杂度。假设有 $m$ 次插入操
作，时间复杂度为 $O(m\log_2n)$。
::::
有时出题人会卡空间，对于不持久化的线段树（不会再用的线段树）合并考虑垃圾回收，将没用的点扔到栈里，弹栈再用。例如关于深度的题，每次 $T_v$ 合并到 $T_u$ 的时候，直接回收 $T_y$ 的点.

只需要在垃圾回收的基础上，先合并重儿子，再到轻儿子，最后再更新自己。这样空间复杂度是 $O(n)$ 的。

当然这题不用。

大致代码如下：

```cpp
void erase(int x){
    //清空所有信息
    bin[++t]=x;
}
void newnode(int &x){
    if(t)x=bin[t--];
    else x=++cnt;
}
int merge(int p,int q,int l,int r){
    if(!p||!q)return p+q;
    if(l==r){
      //合并信息
      erase(q);
      return p; 
    }
    ls[p]=merge(ls[p],ls[q],l,md);
    rs[p]=merge(rs[p],rs[q],md+1,r);
    erase(q);
    up(p);
    return p;
}

//dfs 时先重儿子，再轻儿子，再更新自己
```

### $0$ 操作，线段树分裂

有两种常见的分裂方式：

1. 按排名分裂（将线段树 $p$ 中排名大于 $k$ 的所有元素分裂给线段树 $q$，即保留 $k$ 个）
   - 设 $v$ 为 $p$ 左子树的节点数。
   - 若 $k<v$，$p$ 的右子树全部给 $q$，分裂左子树。
   - 若 $k=v$，$p$ 的右子树全部给 $q$，结束。
   - 若 $k>v$，递归分裂 $x$ 的右子树，保留 $k-v$ 个。
   ```cpp
   void split_rank(int &p,int &q,int k) {
    	if(!p)return;
    	if(!q)q=new_node();
    	int v=sz[ls[p]];
    	if(k>v) {
    		split_rank(rs[p],rs[q],k-v);
    	}else{
    		rs[q]=rs[p];
    		rs[p]=0;
    		if(k<v){
    			split_rank(ls[p],ls[q],k);
    		}
    	}
    	up(p);up(q);
   }
   ```

2. 按区间分裂（将线段树 $p$ 中区间 $[l1,r1]$ 分裂给 $q$）

   - 类似 modify 一样处理即可：
   ```cpp
   void split(int &p,int &q,int l,int r,int l1,int r1){
		if(l>r1||r<l1)return ;
		if(l>=l1&&r<=r1){
			q=p,p=0;
			return ;
		}
		if(!q)q=++cnt;
		split(ls[p],ls[q],l,md,l1,r1);
		split(rs[p],rs[q],md+1,r,l1,r1);
		up(p),up(q); 
	}
   ```

本题是第二种，不要以为线段树分裂只有区间分裂一种。

### 其他操作：

1. 加入 $x$ 个数字 $q$，即单点修。

2. 查询区间 $[x,y]$ 的数的个数，即区间查。

3. 查询第 $k$ 小，即线段树上二分。

这三点不展开，默认大家都会。

## code

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long 
const int N=2e5+5;
int n,m,cnt,cntt=1,rt[N];
struct pio{
	#define md (l+r)/2
	int ls[N*25],rs[N*25];
	ll sum[N*25];
	void up(int x){
		sum[x]=sum[ls[x]]+sum[rs[x]];
	}
	void modify(int &x,int l,int r,int y,int a){
		if(!x)x=++cnt;
		if(l==r){
			sum[x]+=a;
			return ;
		}
		if(y<=md)modify(ls[x],l,md,y,a);
		else modify(rs[x],md+1,r,y,a);
		up(x);
	}	
	int merge(int p,int q,int l,int r){
		if(!p||!q)return p+q;
		if(l==r){
			sum[p]+=sum[q];
			sum[q]=0;
			return p;
		}
		ls[p]=merge(ls[p],ls[q],l,md);
		rs[p]=merge(rs[p],rs[q],md+1,r);
		up(p);
		return p;
	}
	void split(int &p,int &q,int l,int r,int l1,int r1){
		if(l>r1||r<l1)return ;
		if(l>=l1&&r<=r1){
			q=p,p=0;
			return ;
		}
		if(!q)q=++cnt;
		split(ls[p],ls[q],l,md,l1,r1);
		split(rs[p],rs[q],md+1,r,l1,r1);
		up(p),up(q); 
	}
	ll query(int x,int l,int r,int l1,int r1){
		if(!x||l>r1||r<l1)return 0;
		if(l>=l1&&r<=r1)return sum[x];
		return query(ls[x],l,md,l1,r1)+query(rs[x],md+1,r,l1,r1);
	}
	ll query2(int x,int l,int r,int k){
		if(l==r){
			if(sum[x]>=k)return l;
			else return -1;
		}
		ll a=sum[ls[x]];
		if(a>=k){
			return query2(ls[x],l,md,k);
		}else return query2(rs[x],md+1,r,k-a);
	}
}tr;
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	cin>>n>>m;
	for(int i=1;i<=n;i++){
		int x;
		cin>>x;
		tr.modify(rt[1],1,n,i,x);
	}
	while(m--){
		int op,p,x,y;
		cin>>op>>p>>x;
		if(op==0){
			cin>>y;
			tr.split(rt[p],rt[++cntt],1,n,x,y);
		}else if(op==1){
			rt[p]=tr.merge(rt[p],rt[x],1,n); 
		}else if(op==2){
			cin>>y;
			tr.modify(rt[p],1,n,y,x);
		}else if(op==3){
			cin>>y;
			cout<<tr.query(rt[p],1,n,x,y)<<'\n';
		}else {
			cout<<tr.query2(rt[p],1,n,x)<<'\n';
		}
	}
	return 0;
}
```

合并例题：P4556,CF208E,CF1009F,U304950,P3521,P7581。
