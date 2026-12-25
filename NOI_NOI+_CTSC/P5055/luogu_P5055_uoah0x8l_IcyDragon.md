## 前言

学习可持久化文艺平衡树之前，建议先学习：

- [普通平衡树](https://www.luogu.com.cn/problem/P3369)
- [文艺平衡树](https://www.luogu.com.cn/problem/P3391)
- [可持久化平衡树](https://www.luogu.com.cn/problem/P3835)

建议使用 FHQ-Treap（无旋 Treap） 实现，因为可持久化平衡树似乎只能用 FHQ-Treap。

假设你已经学会了以上的东西，完全了解可持久化的思想。

## 可持久化文艺平衡树的实现

操作 1 和 2 在[可持久化平衡树](https://www.luogu.com.cn/problem/P3835)中已经实现了，这里不讲，主要讲如何实现区间翻转和区间和。

### 区间翻转

跟[文艺平衡树](https://www.luogu.com.cn/problem/P3391)一样，也是用懒标记。由于我们需要可持久化，所以下传懒标记会有一些不一样。在下传之前，我们要先复制一个新的孩子节点，把标记传到新的节点里去。**由于涉及孩子节点的更改，要先下传，再翻转**。

:::info[下传懒标记参考代码]
```cpp
void pushdown(int u){
	if(t[u].rev){
		if(t[u].lc){
			t[u].lc = copy_node(t[u].lc);//复制节点
			t[t[u].lc].rev ^= 1;//下传标记
		}
		if(t[u].rc){
			t[u].rc = copy_node(t[u].rc);//复制节点
			t[t[u].rc].rev ^= 1;//下传标记
		}
		swap(t[u].lc,t[u].rc);//翻转
		t[u].rev = 0;//清除标记
	}
}
```
:::

`split` 和 `merge` 也有变化，要在分裂/合并前加上 `pushdown`，**记得先复制节点再下传**。

接着区间翻转只需要先分裂出要翻转的区间，再打上懒标记即可。

:::info[参考代码]
```cpp
void reverse(int& rt,int l,int r){
	int x,y,z;
	split(rt,r,x,z);
	split(x,l-1,x,y);
	t[y].rev ^= 1;
	rt = merge(merge(x,y),z);
}
```
:::

### 查询区间和

非常简单，加一个变量维护，`pushup` 时一起更新即可。查询还是先分裂出区间，然后求得答案。

:::info[参考代码]
```cpp
lld query(int& rt,int l,int r){
	int x,y,z;//x是左边剩下的，y是查询的区间，z是右边剩下的
	lld ans;
	split(rt,r,x,z);//
	split(x,l-1,x,y);//分裂出区间
	ans = t[y].s;
	rt = merge(merge(x,y),z);//记得合并回去
	return ans;
}
```
:::

## 时空复杂度

由于每次最多操作 $\log n$ 个节点，每次操作最多新建 $\log n$ 个节点，所以空间复杂度为 $O(n \log n)$。

总复杂度 $O(n \log n)$，与普通的平衡树无异。

## 代码

```cpp
#include<iostream>
#include<random>
#include<ctime>
using namespace std;

typedef long long lld;
const lld INF = -2e9;

mt19937 rd(time(NULL));
struct FHQ_Treap{
	struct Node{
		int lc,rc,pri,sz,rev;
		lld v,s;
	}t[50*500100];
	int _c;
	int rand(){
		return rd();
	}
	int new_node(int x = 0){
		t[++_c] = {0,0,rand(),1,0,x,x};
		return _c;
	}
	int copy_node(int x){
		t[++_c] = t[x];
		return _c;
	}
	void pushup(int x){
		t[x].sz = t[t[x].lc].sz+t[t[x].rc].sz+1;
		t[x].s = t[t[x].lc].s+t[x].v+t[t[x].rc].s;
	}
	void pushdown(int u){
		if(t[u].rev){
			if(t[u].lc){
				t[u].lc = copy_node(t[u].lc);
				t[t[u].lc].rev ^= 1;
			}
			if(t[u].rc){
				t[u].rc = copy_node(t[u].rc);
				t[t[u].rc].rev ^= 1;
			}
			swap(t[u].lc,t[u].rc);
			t[u].rev = 0;
		}
	}
	void split(int u,int x,int& l,int& r){
		if(!u){
			l = r = 0;
			return;
		}
		int v = copy_node(u);
		pushdown(v);
		if(t[t[v].lc].sz+1 <= x){
			l = v;
			split(t[v].rc,x-t[t[v].lc].sz-1,t[v].rc,r);
		}else{
			r = v;
			split(t[v].lc,x,l,t[v].lc);
		}
		pushup(v);
	}
	int merge(int l,int r){
		if(!l || !r){
			return l+r;
		}
		int v;
		if(t[l].pri > t[r].pri){
			v = copy_node(l);
			pushdown(v);
			t[v].rc = merge(t[v].rc,r);
			pushup(v);
			return v;
		}else{
			v = copy_node(r);
			pushdown(v);
			t[v].lc = merge(l,t[v].lc);
			pushup(v);
			return v;
		}
	}
	void insert(int& rt,int p,lld x){
		int l,r;
		split(rt,p,l,r);
		rt = merge(merge(l,new_node(x)),r);
	}
	void erase(int& rt,int x){
		int l,r,p;
		split(rt,x,l,r);
		split(l,x-1,l,p);
		p = merge(t[p].lc,t[p].rc);
		rt = merge(merge(l,p),r);
	}
	void reverse(int& rt,int l,int r){
		int x,y,z;
		split(rt,r,x,z);
		split(x,l-1,x,y);
		t[y].rev ^= 1;
		rt = merge(merge(x,y),z);
	}
	lld query(int& rt,int l,int r){
		int x,y,z;
		lld ans;
		split(rt,r,x,z);
		split(x,l-1,x,y);
		ans = t[y].s;
		rt = merge(merge(x,y),z);
		return ans;
	}
}t;
int r[500100];//每个版本所对应的根节点

int main(){
	ios::sync_with_stdio(false);
	cin.tie(0);cout.tie(0);
	int n,o;
	lld v,p,x,l,_r,last=0;
	cin>>n;
	for(int _ = 1; _ <= n; _++){//_ 是当前的版本号
		cin>>v>>o;
		r[_] = r[v];
		if(o == 1){
			cin>>p>>x;
			p ^= last;x ^= last;
			t.insert(r[_],p,x);
		}
		else if(o == 2){
			cin>>p;
			p ^= last;
			t.erase(r[_],p);
		}
		else if(o == 3){
			cin>>l>>_r;
			l ^= last;_r ^= last;
			t.reverse(r[_],l,_r);
		}
		else{
			cin>>l>>_r;
			l ^= last;_r ^= last;
			cout<<(last=t.query(r[_],l,_r))<<'\n';
		}
	}
	return 0;
}
```
