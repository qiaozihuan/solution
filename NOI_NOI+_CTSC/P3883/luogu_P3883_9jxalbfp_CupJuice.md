注意到这题需要多种字符串匹配，所以这一道很显然是 AC 自动机的模板题。

不会的建议先做 [AC 自动机板子题](https://www.luogu.com.cn/problem/P5357)。

本题思路很简单，只要把每种定式拼在一起后进行匹配就可以了。

时间复杂度为 $O(L_p+L_t+n)$，其中 $L_p$ 为所有模式串总长度，$L_t$ 为文本串总长度，$n$ 为模式串个数。

空间复杂度 $O(L_p+N)$，其中 $N$ 为预分配节点数上限。本题最好用动态数组，我就是在空间上调了好久。

```cpp
#include<bits/stdc++.h>
using namespace std;

const int N=900005;
int n,m,tot,tot2;

map<int,int>mp;
string s,p;

vector<string>name;
vector<int>tr[24],fail,cnt,num,vis,order;
vector<int>nd[N];

// 初始化字符映射
void init(){
	int cnt=0;
	mp['K']=++cnt;mp['Q']=++cnt;
	mp['B']=++cnt;mp['N']=++cnt;
	mp['R']=++cnt;mp['P']=++cnt;
	for(int i='a';i<='h';i++)mp[i]=++cnt;
	for(int i='1';i<='8';i++)mp[i]=++cnt;
	mp['x']=++cnt;
}

// 插入模式串
void cr(string ss,int id){
	int u=0;
	for(int i=0;i<ss.size();i++){
		int c=mp[ss[i]];
		if(tr[c].size()<=u)tr[c].resize(u+1);
		if(!tr[c][u]){
			tr[c][u]=++tot;
			fail.resize(tot+1);
			cnt.resize(tot+1);
			vis.resize(tot+1);
			order.resize(tot+1);
		}
		u=tr[c][u];
	}
	cnt[u]++;
	nd[u].push_back(id);
}

// 构建AC自动机失败指针
void build(){
	queue<int> q;
	for(int i=1;i<=23;i++)if(tr[i].size()>0&&tr[i][0])q.push(tr[i][0]);
	while(!q.empty()){
		int u=q.front();q.pop();
        order[++tot2]=u;
		for(int i=1;i<=23;i++){
			if(tr[i].size()<=u)tr[i].resize(u+1);
			if(tr[i][u]){
				fail[tr[i][u]]=tr[i][fail[u]];
				q.push(tr[i][u]);
			}
			else{
				tr[i][u]=tr[i][fail[u]];
			}
		}
	}
}

// 文本串匹配，标记经过节点
void cx(string ss){
	int u=0;
	for(int i=0;i<ss.size();i++){
		int c=mp[ss[i]];
		if(tr[c].size()<=u)tr[c].resize(u+1);
		u=tr[c][u];
		vis[u]++;
	}
}

signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0);
    init();
    cin>>n>>m;
    fail.resize(1);
    cnt.resize(1);
    vis.resize(1);
    order.resize(1);
    int idx=0;
    while(n--){
    	++idx;
    	int xn;
		cin>>xn;
		string tmp;
		getline(cin,tmp);// 记得吃掉换行符！！！
		if(name.size()<=idx)name.resize(idx+1);
		getline(cin,name[idx]);
		p="";
		for(int i=1;i<=xn;i++){
			cin>>s;
			p+=s;
		}
		cr(p,idx);
	}
	
	build();
	s="";
	string h;
	for(int i=1;i<=m;i++){
		cin>>h;
		s+=h;
	}
	cx(s);
    for(int i=tot2;i>=1;i--){
        int u=order[i];
        vis[fail[u]]+=vis[u];
    }
    // 统计匹配结果
    num.resize(idx+1);
    for(int i=1;i<=tot;i++){
        if(cnt[i]){
            for(int id:nd[i]){
                num[id]+=vis[i];
            }
        }
    }
    
	for(int i=1;i<=idx;i++){
		if(num[i]>0)cout<<name[i]<<"\n";
	}
	return 0;
}
```
