先考虑特殊性质。当 $T$ 中全是 `+` 时，只需要考虑 $S$ 是否能全部变成 `+` 即可。  

我们可以先模拟一下变换的过程。将连续的 `+` 或 `-` 分段，相邻的两段一定是异号，所以一段 `-` 能变成 `+`，当且仅当当前它旁边的 `+` 段段长大于该段长。  

考虑从前往后加入每一个段，用栈维护。

如果当前段为 `+`，那么考虑栈顶的段：如果栈顶的段为 `-`，那么判断是否能消掉栈顶，不能则退出，能就将栈顶取出，当前段长加上栈顶段长，进入下一轮循环。如果栈顶的段为 `+`，那么同上直接将段长加上栈顶段长，进入下一循环。循环过后将当前段入栈。  

反之，如果当前段为 `-`，和上面一样都是要尽可能的消掉 `-` 段，使得 `+` 段长度尽可能的大。可以证明此时，当前栈顶的段为 `+`，所以我们只需要判断此时栈顶是否能消掉该段，不能就结束，否则就将段长加上栈顶段长，之后与上面的方法一样。  

最后加入完后，如果栈为空或只有 `+` 的段，说明 $S$ 可以变换为 $T$。

知道了特殊性质怎么做，普通情况就很好考虑了。首先很显然的一点是如果存在 $1 \le i <n$ 满足 $t_i \ne t_{i+1}$ 且 $s_i = s_{i+1}$，则非法。而排除上述情况后，我们发现也可以把 $T$ 分段，对于每一段用特殊性质的方法判断，只有每一段合法，$S$ 才能变换成 $T$。  
```cpp
#include<bits/stdc++.h>
using namespace std;
long long T,vis[1000010],idx,a[1000010]; 
string s,t;
char c[1000010];
struct node{
	char x;
	long long len;
};
bool solve(long long x,long long y,char ch){
	idx=0;
	long long l=x,r;
	for(int i=x+1;i<=y+1;i++)
		if(s[i]!=s[i-1])
			r=i-1,a[++idx]=r-l+1,l=i,c[idx]=s[i-1];
	stack<node>st;
	for(int i=1;i<=idx;i++){
		if(c[i]==ch){
			long long res=a[i];
			while(!st.empty()){
				bool bj=0;
				if(st.top().x==ch)res+=st.top().len,st.pop(),bj=1;
				else if(st.top().x!=ch&&st.top().len<res)res+=st.top().len,st.pop(),bj=1;
				if(!bj)break;
			}
			st.push((node){c[i],res});
		}
		else {
			long long res=a[i],flag=0;
			while(!st.empty()){
				bool bj=0;
				if(flag==0&&st.top().x==ch&&st.top().len>res)
					flag=1,res+=st.top().len,st.pop(),bj=1;
				else if(flag==1){
					if(st.top().x==ch)res+=st.top().len,st.pop(),bj=1;
					else if(st.top().x!=ch&&st.top().len<res)res+=st.top().len,st.pop(),bj=1;					
				}
				if(!bj)break;
			}
			if(flag==1)st.push((node){ch,res});
			else st.push((node){c[i],res});
		}
	}
	if(st.empty()||(st.size()==1&&st.top().x==ch))return true;
	else return false;
}
int main(){
	scanf("%lld",&T);
	while(T--){
		cin>>s>>t;
		if(s.size()!=t.size())continue;
		long long n=s.size();
		s=" "+s,t=" "+t;
//		memset(vis,0,sizeof(vis));
		for(int i=1;i<=n;i++){
			if(s[i]!=s[i-1])vis[i]=1;
			else vis[i]=0;
		}
		bool flag=0;
		for(int i=2;i<=n;i++)
			if(t[i]!=t[i-1]&&(vis[i]==0||s[i-1]==t[i]||t[i-1]==s[i]))flag=1;
		if(flag){printf("No\n");continue;}
		long long l=1,r;
		for(int i=2;i<=n+1;i++){
			if(t[i]!=t[i-1]){
				r=i-1;
				if(!solve(l,r,t[i-1])){
					flag=1;
					break;
				}
				l=i;
			}
		}
		if(flag)printf("No\n");
		else printf("Yes\n");
	}
	return 0;
}
```
