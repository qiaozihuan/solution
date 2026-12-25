## 思路
可以对操作建立一棵版本树，就是对操作 $i$ 连一条 $k$ 到 $i$ 的边。于是就可以像线段树分治一样递归处理。

答案用一个 $t$ 记录，表示集合中存活的家族数量。

分析每一个操作如何处理。

### 合并操作
按质合并两节点的祖先。同时相加更新 $t$。

### 灭绝操作
打标记表示删除，并更新所在集合的答案。

### 迁徙操作
可以先让 $a$ 在原集合灭绝，在建立一个新节点连接到 $b$，所以这里需要一个 $id_i$ 表示第 $i$ 个家族当前对应的编号。

### 查询操作
按题目输出即可。

## 代码
```cpp
#include<bits/stdc++.h>
using namespace std;
int n,m,op[1000005],k,x[1000005],y[1000005],f[1000005],h[1000005],id[1000005],t[1000005],cnt,s[1000005];
bool die[1000005];
vector<int> l[1000005];
struct change{
	int tp,i,s;
};
vector<change> c[1000005];
int fd(int x){
	while(f[x]!=x)x=f[x];
	return x;
}
void merge(int i,int x,int y){
	if(x==y)return ;
	if(h[x]<h[y])swap(x,y);
	c[i].push_back({3,x,t[x]});
	c[i].push_back({4,x,h[x]});
	c[i].push_back({2,y,y});
	h[x]+=h[y];
	t[x]+=t[y];
	f[y]=x;
	return ;
}
void del(int i,int u){
	c[i].push_back({3,u,t[u]});
	t[u]--;
	return ;
}
void aa(int i){
	int u,v,cur=cnt;
	if(op[i]==1&&!die[x[i]]&&!die[y[i]]){
		u=fd(id[x[i]]);
		v=fd(id[y[i]]);
		merge(i,u,v);
	}
	if(op[i]==2&&!die[x[i]]){
		u=fd(id[x[i]]);
		del(i,u);
		c[i].push_back({5,x[i],0});
		die[x[i]]=1;
	}
	if(op[i]==3&&!die[x[i]]&&!die[y[i]]){
		u=fd(id[x[i]]);
		v=fd(id[y[i]]);
		if(u!=v){
			del(i,u);
			c[i].push_back({1,x[i],id[x[i]]});
			cnt++;
			id[x[i]]=cnt;
			h[cnt]=t[cnt]=1;
			f[cnt]=cnt;
			merge(i,cnt,v);
		}
	}
	if(op[i]==4){
		if(die[x[i]]||die[y[i]])s[i]=0;
		else s[i]=(fd(id[x[i]])==fd(id[y[i]]));
	}
	if(op[i]==5){
		if(!die[x[i]])s[i]=t[fd(id[x[i]])];
		else s[i]=0;
	}
	for(auto &j:l[i])aa(j);
	for(int j=c[i].size()-1;j>=0;j--){
		if(c[i][j].tp==1)id[c[i][j].i]=c[i][j].s;
		if(c[i][j].tp==2)f[c[i][j].i]=c[i][j].s;
		if(c[i][j].tp==3)t[c[i][j].i]=c[i][j].s;
		if(c[i][j].tp==4)h[c[i][j].i]=c[i][j].s;
		if(c[i][j].tp==5)die[c[i][j].i]=c[i][j].s;
	}
	cnt=cur;
	return ;
}
int main(){
	ios::sync_with_stdio(false);
	cin.tie(0);
	cin>>n>>m;
	for(int i=1;i<=n;i++){
		f[i]=i;
		id[i]=i;
		t[i]=1;
		h[i]=1;
	}
	for(int i=1;i<=m;i++){
		cin>>op[i]>>k;
		l[k].push_back(i);
		if(op[i]==1||op[i]==3||op[i]==4)cin>>x[i]>>y[i];
		if(op[i]==2||op[i]==5)cin>>x[i];
	}
	cnt=n;
	aa(0);
	for(int i=1;i<=m;i++){
		if(op[i]==4){
			if(s[i]==1)cout<<"Yes\n";
			else cout<<"No\n";
		}
		if(op[i]==5){
			cout<<s[i]<<"\n";
		}
	}
	return 0;
}
```
