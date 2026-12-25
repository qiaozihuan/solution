## 做法  

这里提供一种写法，与现有两篇略有不同。  
首先我们可以发现，在同一个字符串中相邻又相同的两个字符，在最优操作里必定不会分开。  
所以我们考虑压缩字符串，举个例子：$\texttt{aabbbaa}$ 可以压缩成 $\texttt{aba}$。  
压缩后可以发现，我们真正要操作的字符串一定形如 $\texttt{ababa\ldots}$ 或 $\texttt{babab\ldots}$。  
于是我们的目标就变成了如何使这两个字符串一个变成 $\texttt{a}$，另一个变成 $\texttt{b}$，同时操作数最小。  

首先显然的是，在一次操作中，我们只可能消除掉至多 $2$ 个字符。  
如何做到最优呢？我们分类讨论：  
1. 两个字符串首字母相同。  
    + 普通操作：  
        现在我们面临的是两个形如 $\texttt{ababa\ldots}$ 的字符串，显然我们只要将一个串开头的 $\texttt{a}$ 挪到另一个串的开头，就可以消除掉一个字符。  
    + 更优操作：  
        考虑更优操作，可以发现我们只需要交换一个串的 $\texttt{ab}$ 和另一个串的 $\texttt{a}$，就可以消除掉两个字符。  
        仅当有一个串的长度 $>2$ 时才能使用该操作，原因显然。  
    + 特殊操作：  
        如果有一个串的长度为 $1$ 呢？再次分类讨论：  
        当另一个串长度为 $2$ 或 $4$ 时，显然使用普通操作；为 $3$ 时，显然使用更优操作；那么 $>4$ 呢？这时候我们就要使用特殊操作了。  
        特殊操作就是把一个串开头的 $\texttt{aba}$ 挪到另一个串的开头，但为什么要这么做呢？  
        考虑 $\texttt{a}$ 和 $\texttt{ababa}$，如果我们使用普通操作（更优操作用不了），最小操作次数为 $4$，但是使用特殊操作就可以降到 $3$ 次。  
        究其根本，普通操作每次只能消除掉一个字符，而特殊操作后形成的 $\texttt{aba}$ 和 $\texttt{ba}$ 交换开头第一个字符后却可以消除掉两个字符。  
        综上所述，仅当有一个串的长度为 $1$ 且另一个串的长度 $>4$ 时才能使用特殊操作。  
        
2. 两个字符串首字母不相同。  
    + 普通操作：  
        现在我们面临的是一个形如 $\texttt{ababa\ldots}$ 和一个形如 $\texttt{babab\ldots}$ 的字符串，显然我们只要交换一个串开头的 $a$ 和另一个串开头的 $b$，就可以消除掉两个字符。  
    + 更优操作：  
        我们发现当有一个串的长度为 $1$ 时，使用普通操作只能消除掉一个字符，操作次数为另一个串的长度减 $1$。发现这样效率实在是低下，有没有什么优化方法呢？  
        当然有，考虑交换较长串开头的前三个字符和较短串开头的第一个字符。虽然这样依然只能消除掉两个字符，但是关键在于：它**平衡**了两个串的长度，使得只能用普通操作消除一个字符的情况出现得更少。  
        当然，仅当有一个串长度 $>4$ 时才可使用更优操作。  

在具体代码实现中，如果一次操作涉及的两串前缀长度不同，则钦定较长串涉及的前缀更长，这也是平衡两串长度的体现。比方说 $\texttt{abab}$ 和 $\texttt{ababab}$，变成 $\texttt{ab}$ 和 $\texttt{ababab}$ 显然在后续操作中更劣。  

笔者不敢保证已经列出所有情况，但依此写出的代码可以通过数据更全的 [AB-Strings](https://www.luogu.com.cn/problem/CF1012D)，如果有数据可以 hack，欢迎提出。  

至于代码具体实现，笔者使用了两个栈来分别维护两个字符串，所以倒序压缩字符串并加入栈中。不过使用 vector 也是可以的。  
具体细节看代码吧，虽然比别的要长一些，但细节不太多。  

## 代码  
此代码略有压行，还请见谅。  
```cpp
#include <bits/stdc++.h>
using namespace std;
const int N=2e5+5;
struct node{
	int op,num;
	node(int _op=0,int _num=0){
		op=_op;num=_num;
	}
};
char a[N],b[N];
stack <node> st[2];
vector <node> ans;
void split(char *s,int op){
	for(int n=strlen(s+1),i=n,num=1;i>=1;i--){
		if(s[i]==s[i-1]) num++;
		else st[op].push({s[i]-'a',num}),num=1;
	}
}
inline node gtop(int op){
	node res=st[op].top();st[op].pop();
	return res;
}
void insert(int op,node &x){
	if(st[op].size()) x.num+=gtop(op).num;
	st[op].push(x);
}
#define add(x,y) insert(from,y);insert(to,x)
#define addans(x,y) ans.emplace_back((from?y:x),(to?y:x))
void merge(int from,int to){
	if(st[from].size()>4&&st[to].size()==1){
		node a=gtop(from),b=gtop(from),c=gtop(from);
		addans(a.num+b.num+c.num,0);
		insert(to,c);st[to].push(b);
		st[to].push(a);
	}
	else if(st[from].size()>3){
		node x=gtop(from),y=gtop(from),z=gtop(to);
		addans(x.num+y.num,z.num);add(y,z);
		st[to].push(x);
	}
	else{
		node x=gtop(from),y=gtop(to);
		addans(x.num,0);y.num+=x.num;
		st[to].push(y);
	}
}
void exchange(int from,int to){
	if(st[from].size()>4){
		node a=gtop(from),b=gtop(from),c=gtop(from),d=gtop(to);
		addans(a.num+b.num+c.num,d.num);add(c,d);
		st[to].push(b);st[to].push(a);
	}
	else{
		node x=gtop(from),y=gtop(to);
		addans(x.num,y.num);add(x,y);
	}
}
#define get(x,op) cin>>(x+1);split(x,op)
#define solve(function)\
	if(st[0].size()>=st[1].size()) function(0,1);\
	else function(1,0);
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0); cout.tie(0);
	get(a,0);get(b,1);
	while(st[0].size()>1||st[1].size()>1){
		if(st[0].top().op==st[1].top().op)
			solve(merge)
		else solve(exchange)
	}
	cout<<ans.size()<<'\n';
	for(auto x:ans) cout<<x.op<<' '<<x.num<<'\n';
	return 0;
}
```
