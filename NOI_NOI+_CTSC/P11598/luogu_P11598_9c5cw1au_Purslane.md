# Solution

本题等价于：给出整数序列 $t_{1,2,\cdots,n}$ 使得：$|t_i-t_{i+1}| \le h$，且 $\sum_{i=1}^n |t_i-s_i|$ 最小。

注意到没必要限制 $t$ 是非负整数，因为 $t_i < 0$ 显然不优。设 $dp_{i,j}$ 为，使得 $t_i=j$ 的最小答案。

转移显然为：

$$
dp_{i,j} = | s_i - j | + \min_{j-h \le k \le j+h} dp_{i-1,k}
$$

一个预感是，$dp_{i,j}$ 为凸函数（这种东西很难数据结构优化）。试试确实如此。

那考虑 $z_{i,j}=\min_{j-h \le k \le j+h} dp_{i-1,k}$ 的形态，发现如下图所示：

![](https://s21.ax1x.com/2025/01/28/pEVnDHO.png)

因此考虑维护斜率的连续段，发现只有：

1. 二分找到第一个 $>0$ 的位置。
2. 插入一段数。
3. 区间 $\pm 1$。

发现可以使用平衡树加速，复杂度 $O(n \log n)$。

```cpp
#include<bits/stdc++.h>
#define int long long
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=2e5+10; 
mt19937 myrand(time(NULL));
int n,h,s[MAXN],fval,rt,tot;
struct Node {int len,tag,k,sze,key,lson,rson;}t[MAXN<<1];
int get_node(int k) {return t[++tot]={0,0,k,0,myrand(),0,0},tot;}
void assign(int u,int ad) {return t[u].k+=ad,t[u].tag+=ad,void();}
void push_up(int u) {return t[u].sze=t[t[u].lson].sze+t[t[u].rson].sze+t[u].len,void();}
void push_down(int u) {return assign(t[u].lson,t[u].tag),assign(t[u].rson,t[u].tag),t[u].tag=0,void();}
void split1(int u,int &p,int &q) {
	if(!u) return p=q=0,void();
	push_down(u);
	if(t[u].k<0) return p=u,split1(t[u].rson,t[u].rson,q),push_up(u),void();
	return q=u,split1(t[u].lson,p,t[u].lson),push_up(u),void();
}
void split2(int u,int s,int &p,int &q) {
	if(!u) return p=q=0,void();
	push_down(u);
	if(t[t[u].lson].sze>=s) return q=u,split2(t[u].lson,s,p,t[u].lson),push_up(u),void();
	if(t[t[u].lson].sze+t[u].len>s) {
		int v=get_node(t[u].k);
		int len1=s-t[t[u].lson].sze;
		int len2=t[u].len-len1;
		t[u].len=len1,t[v].len=len2,t[v].rson=t[u].rson,t[u].rson=0;
		return p=u,q=v,push_up(u),push_up(v),void();	
	}
	return p=u,split2(t[u].rson,s-t[t[u].lson].sze-t[u].len,t[u].rson,q),push_up(u),void();
}
int merge(int u,int v) {
	if(!u||!v) return u|v;
	push_down(u),push_down(v);
	if(t[u].key<=t[v].key) return t[u].rson=merge(t[u].rson,v),push_up(u),u;
	return t[v].lson=merge(u,t[v].lson),push_up(v),v;
}
void dfs(int u) {
	if(!u) return ;
	push_down(u),dfs(t[u].lson),dfs(t[u].rson);
	if(t[u].k<0) fval+=t[u].k*t[u].len;
	return ;	
}
signed main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>n>>h;
	ffor(i,1,n) cin>>s[i];
	fval=s[1];
	int id1=get_node(-1),id2=get_node(1);
	t[id1].len=t[id1].sze=s[1],t[id2].len=t[id2].sze=1000000000;
	rt=merge(id1,id2);
	ffor(i,2,n) {
		int A,B,C;
		split1(rt,A,B),C=get_node(0),t[C].len=t[C].sze=h*2;
		rt=merge(A,merge(C,B));
		split2(rt,s[i]+(i-1)*h,A,B);
		fval+=abs(s[i]+(i-1)*h);
		assign(A,-1),assign(B,1);
		rt=merge(A,B);
	}
	dfs(rt);
	cout<<fval;
	return 0;
}
```
