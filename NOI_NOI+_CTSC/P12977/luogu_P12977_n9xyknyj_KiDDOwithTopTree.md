[传送门](https://www.luogu.com.cn/problem/P12977)。

诡异 PAM 做法，成功跑到接近最劣解。

貌似找回文串然后找问号位置有点难，可以转化思路考虑统计每个 $i$ 总共出现几次。

代码总体分五段：

1. 正着做 PAM，构建 fail 树。
2. 遍历**回文树**，统计满足“```?``` 的个数大于等于小写英文字符的个数”的回文树节点。
3. 遍历 **fail 树**，统计有子串关系的满足“```?``` 的个数大于等于小写英文字符的个数”的总数。这样每个满足条件的回文串都必定会在结尾时统计一次。
4. 反着做一遍，将回文串的开头统计一遍。
5. $3. 4.$ 两步使用**差分**，就可以统计出 $i$ 出现几次。

最后，PAM 的空间爆炸，可以使用链式前向星，应该也可以使用 map，~~但是我并不会~~。

```cpp
#include<iostream>
#include<cstring>
using namespace std;
const int N=5e6+10;
struct edge_node{
	int to;
	int val;
	int nxt;
};
struct edge{
	edge_node e[N];
	int head[N],tot;
	edge(){memset(head,-1,sizeof head);}
	inline void add(int from,int to,int val){
		e[tot].to=to;
		e[tot].val=val;
		e[tot].nxt=head[from];
		head[from]=tot++;
	}
	void clear(){
		memset(head,-1,sizeof head);
		tot=0;
	}
};
edge e,ch;
string s;
int a[N];
int fail[N],lth[N],tot=1;
int sum[N];
__int128 ans[N];
__int128 res;
bool bo[N];
void dfs1(int u){
	if(sum[u]*2>=lth[u]&&u>=2) bo[u]=true;
	for(int i=ch.head[u];~i;i=ch.e[i].nxt){
		int v=ch.e[i].to,w=ch.e[i].val;
		sum[v]=sum[u];
		if(w==26)
			if(u!=1) sum[v]+=2;
			else sum[v]++;
		dfs1(v);
	}
}
int dep[N];
void dfs2(int u){
	for(int i=e.head[u];~i;i=e.e[i].nxt){
		int v=e.e[i].to;
		dep[v]=dep[u]+bo[v];
		dfs2(v);
	}
}
int check(int u,int v){
	for(int i=ch.head[u];~i;i=ch.e[i].nxt)
		if(ch.e[i].val==v) return ch.e[i].to;
	return false;
}
int sta[N],top;
signed main(){
	int len;
	cin>>len>>s;
	for(int i=1;i<=len;i++)
		a[i]=(s[i-1]=='?'?26:s[i-1]-'a');
	a[0]=a[len+1]=-1;
	int last=0;
	fail[0]=1,fail[1]=0;
	lth[0]=0,lth[1]=-1;
	for(int i=1;i<=len;i++){
		while(a[i-lth[last]-1]!=a[i])
			last=fail[last];
		if(!check(last,a[i])){
			lth[++tot]=lth[last]+2;
			int j=fail[last];
			while(a[i-lth[j]-1]!=a[i])
				j=fail[j];
			fail[tot]=check(j,a[i]);
			ch.add(last,tot,a[i]);
		}
		last=check(last,a[i]);
	}
	dfs1(0),dfs1(1);
	for(int i=2;i<=tot;i++)
		e.add(fail[i],i,0);
	dfs2(0),dfs2(1);
	last=0;
	for(int i=1;i<=len;i++){
		while(a[i-lth[last]-1]!=a[i])
			last=fail[last];
		last=check(last,a[i]);
		ans[i+1]-=dep[last];
	}
	e.clear(),ch.clear();
	memset(bo,false,sizeof bo);
	tot=1,last=0;
	fail[0]=1,fail[1]=0;
	lth[0]=0,lth[1]=-1;
	for(int i=len;i>=1;i--){
		while(a[i+lth[last]+1]!=a[i])
			last=fail[last];
		if(!check(last,a[i])){
			lth[++tot]=lth[last]+2;
			int j=fail[last];
			while(a[i+lth[j]+1]!=a[i])
				j=fail[j];
			fail[tot]=check(j,a[i]);
			ch.add(last,tot,a[i]);
		}
		last=check(last,a[i]);
	}
	dfs1(0),dfs1(1);
	for(int i=2;i<=tot;i++)
		e.add(fail[i],i,0);
	dfs2(0),dfs2(1);
	last=0;
	for(int i=len;i>=1;i--){
		while(a[i+lth[last]+1]!=a[i])
			last=fail[last];
		last=check(last,a[i]);
		ans[i]+=dep[last];
	}
	for(__int128 i=1;i<=len;i++){
		ans[i]+=ans[i-1];
		if(a[i]==26) res=res+i*ans[i];
	}
	while(res){
		sta[++top]=res%10;
		res/=10;
	}
	if(!top) cout<<"0\n";
	while(top) cout<<sta[top--];
}
/*
5
?aaa?
*/
```
