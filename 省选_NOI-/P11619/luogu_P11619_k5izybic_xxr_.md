### **撤回操作要倒着撤！**

如果没有操作 $2$，那么实际上就是裸的二维数点问题。

设当前这个线段是 $[l,r]$ 如果有线段 $[l',r']$ 和它有交，无非是两种情况：
1. 当 $l' < l$ 时，需要满足 $l\leq r'< r$。
2. 当 $r' > r$ 时，需要满足 $l < l' \leq r$。

所以，如果当前线段和之前的线段有交集，那么必定满足原来线段中右端点是 $[l,r)$ 范围内，左端点小于 $l$。或者是左端点是 $(l,r]$ 范围内，且右端点大于 $r$。

这两者可以用线段树维护区间最小值，最大值分别实现。

那么如果带修改，且不强制在线。我们可以考虑把询问离线下来，做线段树分治，这样只有加的操作和撤回操作。

加操作和上述相同，撤回操作可以用一个栈实现，注意我开头所说，要从后往前倒着撤回，因为最后的是递归刚进来的。

撤回操作可以使用 `vector` 实现，具体实现请看代码。

代码：
```cpp
#include<iostream>
#include<utility>
#include<vector>

#define pii std::pair<int,int>

inline void rd(int & x){
	x = 0;char c = getchar();
	while(!(c >= '0' && c <= '9')) c = getchar();
	while(c >= '0' && c <= '9'){
		x = (x << 3) + (x << 1) + (c ^ 48);
		c = getchar(); 
	}
}

const int N = 2e5 + 5;
int n,q,mn[N << 2],mx[N << 2];
int op[N],l[N],r[N],nxt[N];
std::vector<pii> line[N << 2];
bool is[N << 2];
inline int ls(int x){return x << 1;}
inline int rs(int x){return x << 1 | 1;}

void build(int x,int l,int r){
	mn[x] = n + 1,mx[x] = 0;
	if(l == r){
		return;
	}
	int mid = (l + r) >> 1;
	build(ls(x),l,mid);
	build(rs(x),mid + 1,r);
}
void add_lines(int u,int l,int r,int ql,int qr,pii li){
	if(ql <= l && qr >= r){
		line[u].push_back(li);
		return;
	}
	int mid = (l + r) >> 1;
	if(ql <= mid) add_lines(ls(u),l,mid,ql,qr,li);
	if(qr > mid) add_lines(rs(u),mid + 1,r,ql,qr,li);
}
int query_min(int u,int l,int r,int ql,int qr){
	if(ql > qr) return n + 1;
	if(qr < l || ql > r) return n + 1;
	if(ql <= l && qr >= r) return mn[u];
	int mid = (l + r) >> 1;
	return std::min(query_min(ls(u),l,mid,ql,qr),query_min(rs(u),mid + 1,r,ql,qr));
}
int query_max(int u,int l,int r,int ql,int qr){
	if(ql > qr) return 0;
	if(qr < l || ql > r) return 0;
	if(ql <= l && qr >= r) return mx[u];
	int mid = (l + r) >> 1;
	return std::max(query_max(ls(u),l,mid,ql,qr),query_max(rs(u),mid + 1,r,ql,qr));
}
void upd_min(int u,int l,int r,int x,int k,std::vector<pii> &s){
	s.push_back({u,mn[u]});
	mn[u] = std::min(mn[u],k);
	if(l == r){
		return;
	}
	int mid = (l + r) >> 1;
	(x <= mid ? upd_min(ls(u),l,mid,x,k,s) : upd_min(rs(u),mid + 1,r,x,k,s));
}
void upd_max(int u,int l,int r,int x,int k,std::vector<pii> &s){
	s.push_back({u,mx[u]});
	mx[u] = std::max(mx[u],k);
	if(l == r){
		return;
	}
	int mid = (l + r) >> 1;
	(x <= mid ? upd_max(ls(u),l,mid,x,k,s) : upd_max(rs(u),mid + 1,r,x,k,s));
}
void recover(std::vector<pii> s1,std::vector<pii> s2){
	for(int j = s1.size() - 1;~j; --j){
		mn[s1[j].first] = s1[j].second;
	}
	for(int j = s2.size() - 1;~j; --j){
		mx[s2[j].first] = s2[j].second;
	}
}
void dfs(int u,int l,int r){
	std::vector<pii> s1,s2;
	s1.clear(),s2.clear();
	//s1,s2存的是需要回溯的时候删除的线段
	if(!is[u]){
		for(pii &it : line[u]){
			//[l1,r1] 和 [l2,r2] 有交集且不重当且仅当
			//l1 < l2 且 r2 > r1
			//也就是此时 r1 满足 l2 <= r1 < r2 的
			//查询一下右端点在 [l2,r2) 中 l1 的最小值即可
			int l2 = it.first,r2 = it.second;
			if(l2 < r2){
				if(query_min(1,1,n,l2,r2 - 1) < l2){
					is[u] = true;
					break;
				}
				if(query_max(1,1,n,l2 + 1,r2) > r2){
					is[u] = true;
					break;
				}
			}
			//否则，就是 r1 > r2 的话
			//需要满足 l2 < l1 <= r2
			//那就是查询左端点在 (l2,r2] 中 右端点的最大值 
			upd_min(1,1,n,r2,l2,s1);
			upd_max(1,1,n,l2,r2,s2); 
		}
	}
//	std::cout << u << ' ' << is[u] << '\n';
	if(l == r){
		recover(s1,s2);
		std::cout << (is[u] ? "No\n" : "Yes\n" );
		return;
	}
	is[ls(u)] = is[rs(u)] = is[u];
	int mid = (l + r) >> 1;
	dfs(ls(u),l,mid); dfs(rs(u),mid + 1,r);
	recover(s1,s2);
}
int main(){
	rd( n );rd( q );
	std::fill(is + 1,is + q + 1,false);
	for(int i = 1;i <= q; ++i){
		rd( op[i] );rd( l[i] );
		nxt[i] = q;
		if(op[i] == 1) rd( r[i] );
		else nxt[l[i]] = i - 1;
	}
	build(1,1,n);
	for(int i = 1;i <= q; ++i){
		if(op[i] == 1){
			add_lines(1,1,q,i,nxt[i],std::make_pair(l[i],r[i]));
		}
	}
	dfs(1,1,q);
	return 0;
}
```
