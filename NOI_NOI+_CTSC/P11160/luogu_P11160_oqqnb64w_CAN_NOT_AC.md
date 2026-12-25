:::info[[機械生命体](https://www.luogu.com.cn/problem/P11160)]
> 許してよ、もう
> 分かってよ  
> 此処の正体を  
> 僕ですら僕を  
> 愛せないんだって  
> 感情を持った代償をくれよ  
> 狂っている
>
> 原谅我吧  
> 你应懂得  
> 在这世界上  
> 就连自己也  
> 无法好好地爱自己  
> 让我付出最疯狂的  
> 感情的代价吧
:::

# 题目大意

你需要实现一个数据结构，能够维护以下操作：

1. 往可重集加入/删除一个数
2. 给定 $x,k,v$，求出所有 $lowbit(x\oplus y)\geq 2^k$ 的集合中元素 $y$ 并给它们加上 $v$。
3. 给定 $x$ 求出最大的 $lowbit(x\oplus y)$，其中 $y$ 是集合中元素。

# 实现思路

看到异或最大/最小，想到 01Trie。不考虑操作 $2$ 的修改操作，应该很容易想到从低位到高位建 01Trie。

## 操作 1

01Trie 基本操作。

```cpp
void upd(int &x,int dep,int a,int k){//a:插入删除的数  dep:当前是第 dep 位  k:1 则插入，-1 则删除
	if(!x) x=++p;
	if(dep>MAXH){
		tr[x]+=k;
		return;
	}
	upd(son[x][a&1],dep+1,a>>1,k);
	pushup(x);
}
```


## 操作 3

既然已经给定了 $x$，我们要让从最低位开始，连续的 $0$ 尽量多即可，往 $x$ 对应位的方向走即可。

```cpp
int query(int x,int dep,int a){//a:即大意中的 x
	if(dep>MAXH) return 32;
	if(tr[son[x][a&1]]) return query(son[x][a&1],dep+1,a>>1);//如果可以走就走
	else return dep;//不行那么就止步于此
}
```

## 操作 2

首先，寻找的代码很简单，我们主要讨论加 $v$ 的操作。由于加 $v$ 的是一个单独的子树，我们需要先把它分裂出来才好呢。就像线段树那样。

```cpp
void split(int &x,int &y,int a,int dep,int k){
	if(!x) return;
	if(dep==k){
		y=x,x=0;
		return;
	}
	if(!y) y=++p;
	split(son[x][a&1],son[y][a&1],a>>1,dep+1,k);
	pushup(x),pushup(y);
}
```

考虑使用懒标记来解决这个问题，设节点 $x$ 的子树需要整体加，那么如果 $tag_x\bmod 2=1$ 的话，相当于先子树整体加一，再使 $tag_x\rarr tag_x-1$ 再下传标记即可，可以先做 [P11872](https://www.luogu.com.cn/problem/P11872)。

```cpp
void pushdown(int x){
	if(!x) return;
	if(tag[x]&1){
		swap(son[x][0],son[x][1]);
		if(son[x][0]) tag[son[x][0]]++;//详见 P11872
		tag[x]--;
	}
	if(son[x][0]) tag[son[x][0]]+=tag[x]>>1;//下传标记
	if(son[x][1]) tag[son[x][1]]+=tag[x]>>1;
	tag[x]=0;
}
```

最后把分裂出来的子树再线段树合并回去就好啦！

```cpp
void merge(int &x,int y,int dep){
	if(!x||!y){
		x=x+y;return;
	}
	if(dep>MAXH){
		tr[x]+=tr[y];
		return;
	}
	pushdown(x),pushdown(y);//这里是在合并过程中处理懒标记，其它函数中也要加上
	merge(son[x][0],son[y][0],dep+1);
	merge(son[x][1],son[y][1],dep+1);
	pushup(x);
}
```

:::info[code]

```cpp
//请欣赏纯洁无注释AC代码
void pushup(int x){
	if(!x) return;
	tr[x]=tr[son[x][0]]+tr[son[x][1]];
}

void pushdown(int x){
	if(!x) return;
	if(tag[x]&1){
		swap(son[x][0],son[x][1]);
		if(son[x][0]) tag[son[x][0]]++;
		tag[x]--;
	}
	if(son[x][0]) tag[son[x][0]]+=tag[x]>>1;
	if(son[x][1]) tag[son[x][1]]+=tag[x]>>1;
	tag[x]=0;
}

void upd(int &x,int dep,int a,int k){
	if(!x) x=++p;
	if(dep>MAXH){
		tr[x]+=k;
		return;
	}
	pushdown(x);
	upd(son[x][a&1],dep+1,a>>1,k);
	pushup(x);
}

void split(int &x,int &y,int a,int dep,int k){
	if(!x) return;
	if(dep==k){
		y=x,x=0;
		return;
	}
	if(!y) y=++p;
	pushdown(x);
	split(son[x][a&1],son[y][a&1],a>>1,dep+1,k);
	pushup(x),pushup(y);
}

void merge(int &x,int y,int dep){
	if(!x||!y){
		x=x+y;return;
	}
	if(dep>MAXH){
		tr[x]+=tr[y];
		return;
	}
	pushdown(x),pushdown(y);
	merge(son[x][0],son[y][0],dep+1);
	merge(son[x][1],son[y][1],dep+1);
	pushup(x);
}

int query(int x,int dep,int a){
	pushdown(x);
	if(dep>MAXH) return 32;
	if(tr[son[x][a&1]]) return query(son[x][a&1],dep+1,a>>1);
	else return dep;
}

int main(){
	cin>>n;
	while(n--){
		int op,x,k,v;
		cin>>op>>x;
		if(op==1) upd(root,0,x,1);
		else if(op==2) upd(root,0,x,-1);
		else if(op==3){
			cin>>k>>v;
			int tmp=0;
			split(root,tmp,x,0,k);
			if(tmp) tag[tmp]+=v;
			merge(root,tmp,0);
		}
		else{
			long long k=1ll<<query(root,0,x);
			cout<<k<<endl;
		}
	}
	return 0;
} 
```

:::

进食后人：开 uint。

制作不易，给个赞呗。

# $\text{thank you for watching.}$
