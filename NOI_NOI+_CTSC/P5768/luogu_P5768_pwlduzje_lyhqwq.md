# Solution

字符串匹配问题，遇事不决上 trie。

我们建一颗 trie，把每个 ip 地址存成一个 unsigned int，插入进 trie 里。

接下来考虑查询怎么做

对于 $[a,b]$ 的答案，我们可以用差分思想，将其拆分成 $[1,b]$ 的答案，减去 $[1,a-1]$ 的答案，现在问题就转变为如何求 $[1,x]$ 的答案。

我们考虑将每一个插入的 ip 地址在结束的结点打上标记。

每次查询时，将查询的 ip 地址在 trie 树上从上往下的走，假设我们先遇到了一个标记 $u$，后遇到了一个标记 $v$。

那么显然 $v$ 对应的串显然比 $u$ 对应的串和查询的 ip 地址匹配的长度更长，那么如果 $v$ 对应的串比 $u$ 对应的串先插入，那么 $u$ 对应的串就不会成为答案。

这样我们就可以用一个单调栈或单调队列维护在 trie 上走遇到的标记。最后的答案就是栈或队列里的元素个数。

# Code
```cpp
#include<bits/stdc++.h>
#define uint unsigned int
using namespace std;
const int N=1000005;
int n;
namespace _01trie{
	struct node{
		int ch[2];
		int end;
	}tree[N<<5];
	int cnt=1,id=0;
	void insert(uint val,int len){
		int u=1;
		for(int i=31;32-i<=len;i--){
			int p=((val>>i)&1);
			if(!tree[u].ch[p]) tree[u].ch[p]=++cnt;
			u=tree[u].ch[p];
		}
		tree[u].end=++id;
	}
	int query(uint val,int x){
		stack<int> s;
		int u=1;
		for(int i=31;i>=0;i--){
			int p=((val>>i)&1);
			if(tree[u].ch[p]) u=tree[u].ch[p];
			else break;
			if(tree[u].end&&tree[u].end<=x){
				while(!s.empty()&&s.top()>tree[u].end) s.pop();
				s.push(tree[u].end);
			}
		}
		return s.size();
	}
}
using namespace _01trie;
int main(){
	//freopen(".in","r",stdin);
	//freopen(".out","w",stdout);
	scanf("%d",&n);
	for(int i=1;i<=n;i++){
		char op;
		scanf(" %c",&op);
		if(op=='A'){
			int a,b,c,d,len;
			scanf("%d.%d.%d.%d/%d",&a,&b,&c,&d,&len);
			uint val=(a<<24)+(b<<16)+(c<<8)+d;
			insert(val,len);
		}
		else{
			int a,b,c,d,l,r;
			scanf("%d.%d.%d.%d%d%d",&a,&b,&c,&d,&l,&r);
			uint val=(a<<24)+(b<<16)+(c<<8)+d;
			printf("%d\n",query(val,r)-query(val,l-1));
		}
	}
	return 0;
}

```
