## 思路

先考虑怎么判无解。如果数列中存在三个数 $i,j,k$，满足 $i<j<k$ 且 $a_k<a_i<a_j$，就意味着 $a_i,a_j$ 不可能出现在同一个栈内。因为 $a_j$ 得比 $a_k$ 先出栈，$a_i$ 又得比 $a_j$ 先出栈。所以我们对每组矛盾的 $i,j$ 连边，然后对这张图染色。如果不是二分图，则无解。

接着考虑如何构造字典序最小的方案。首先，如果这个数可以放到第一个栈里，就一定先放第一个栈。

入栈前，要先判断，栈顶是否比当前数还小，如果是，就应该先出栈。而第一个栈开始操作前，还得看第二个栈里有没有**该出栈而还没出的数字**。如果有，先把第二个栈里的数弹出去，再弹第一个栈。最后把当前数入栈。

如果只能放第二个栈了，同样的，先把该弹的弹了，再入栈。

## 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=1e3+5;
struct edge{
	int to,nxt;
}e[N<<1];
int n,a[N],cnt,head[N],minn[N]; 
int col[N],now;
bool flag;
stack<int>sta,stb;
int read(){
	int x=0,f=1;
	char ch=getchar();
	while(ch<'0'||ch>'9'){if(ch=='-')f=-1;ch=getchar();}
	while(ch>='0'&&ch<='9'){x=(x<<3)+(x<<1)+ch-'0';ch=getchar();}
	return x*f;
}
void add(int u,int v){
	e[++cnt].to=v;
	e[cnt].nxt=head[u];
	head[u]=cnt;
}
void dfs(int u){
	for(int i=head[u];i;i=e[i].nxt){
		int v=e[i].to;
		if(!col[v]){
			if(col[u]==1)col[v]=2;
			else col[v]=1;
			dfs(v);
		}
		else{
			if(col[v]==col[u])flag=1;
			//return;
		}
	}
}
int main(){
	freopen("P1155_13.in","r",stdin);
	n=read();
	for(int i=1;i<=n;i++)a[i]=read();
	minn[n+1]=1145141919;
	for(int i=n;i>=1;i--){
		minn[i]=min(minn[i+1],a[i]);
		//cout<<minn[i]<<endl;
	}
	for(int i=1;i<=n;i++){
		for(int j=i+1;j<=n;j++){
			if(a[i]<a[j]&&minn[j+1]<a[i]){
				//cout<<i<<" "<<j<<endl;
				add(i,j);add(j,i);
			}
		}
	}
	for(int i=1;i<=n;i++){
		if(!col[i]){
			col[i]=1;
			dfs(i);
			//cout<<1<<endl;
		}
		//cout<<flag<<endl;
		//for(int j=1;j<=n;j++)cout<<col[j]<<" ";
		//cout<<endl;
	}
	if(flag){puts("0");return 0;}
	//for(int i=1;i<=n;i++)cout<<col[i]<<" ";
	for(int i=1;i<=n;i++){
		//cout<<i<<endl;
		if(col[i]==1){
			while(!sta.empty()&&a[i]>sta.top()){
				while(!stb.empty()&&stb.top()==now+1){
					now++;
					stb.pop();cout<<"d ";
				}
				now=max(now,sta.top());
				sta.pop();cout<<"b ";
			}
			sta.push(a[i]);cout<<"a ";
		}
		else{
			while(!sta.empty()&&sta.top()==now+1){
				now++;
				sta.pop();cout<<"b ";
			}
			while(!stb.empty()&&a[i]>stb.top()){
				now=max(now,stb.top());
				stb.pop();cout<<"d ";
			}
			while(!sta.empty()&&sta.top()==now+1){
				now++;
				sta.pop();cout<<"b ";
			}
			stb.push(a[i]);cout<<"c ";
		}
		//cout<<now<<endl;
		//cout<<endl; 
	}
	while(!sta.empty()&&sta.top()==now+1){
		now++;
		sta.pop();cout<<"b ";
	}
	while(!stb.empty()&&stb.top()==now+1){
		now++;
		stb.pop();cout<<"d ";
	}
	while(!sta.empty()&&sta.top()==now+1){
		now++;
		sta.pop();cout<<"b ";
	}
	while(!stb.empty()&&stb.top()==now+1){
		now++;
		stb.pop();cout<<"d ";
	}
	return 0;
}
/*
10
10 2 8 1 7 9 3 4 5 6
*/
```
