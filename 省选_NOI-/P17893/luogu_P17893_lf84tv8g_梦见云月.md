⛏

强制传送有点搞，会破坏掉我们的一些经典做法，考虑如何消除。

可以这么考虑，把 $(A,B)$ 视作一个点的两端，这样的话一切就又转回了经典问题相似的地方了，接下来是分类讨论：

若 $deg_A=deg_B+1$，此时 $A$ 为起点，是欧拉路径；

若 $deg_A=deg_B+2$，此时 $A$ 为起点，是欧拉回路；

若 $deg_A=deg_B$，无约束。

我们根据这个找到起点，然后再判掉无解的 corner case，剩下的部分就好说了。

被通过人数吓到了，好在没摆。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
int n,m,k;
int fa[1000005];
int in[1000005];

inline int find(int x){
	if (fa[x]!=x){
		fa[x]=find(fa[x]);
	}
	return fa[x];
}
vector<pair<int,int> >vec[1000005];
pair<int,int>b[1000005];
int to[1000005];
int vis[1000005];
int ck[1000005];
int p[1000005];
inline void clear(){
	for (int i=1;i<=n;i++){
		vec[i].clear();
		in[i]=0;
		vis[i]=0;
		p[i]=0;
		to[i]=0;
	}
	for (int i=1;i<=m;i++){
		ck[i]=0;
	}
	return;
}
inline void solve(){
	clear();
	cin>>n>>m>>k;
	for (int i=1;i<=n;i++){
		fa[i]=i;
	}
	for (int i=1;i<=m;i++){
		int x,y;
		cin>>x>>y;
		in[x]++;
		in[y]++;
		vec[x].push_back(make_pair(y,i));
		vec[y].push_back(make_pair(x,i));
		fa[find(x)]=find(y);
	}     
	for (int i=1;i<=k;i++){
		cin>>b[i].first>>b[i].second;
		to[b[i].first]=b[i].second;
		to[b[i].second]=b[i].first;
		fa[find(b[i].first)]=find(b[i].second);
	}
	int flag=1;
	
    int cnt=0;
	int S=-1;
    vector<int> vc;
    vc.clear(); 
	for (int i=1;i<=k;i++){
		int x=b[i].first;
		int y=b[i].second;
		vis[x]=1;
		vis[y]=1;
		int d=in[x]-in[y];
		if (abs(d)>2){
			flag=0;
		}
		if (abs(d)==2){
			cnt++;
			S=(d>0)?x:y;
		}
		else if (d==1){
			vc.push_back(x);
		}
		else if (d==-1){
			vc.push_back(y);
		}	
	}
	for (int i=1;i<=n;i++){
		if (!vis[i] && in[i]%2){
			vc.push_back(i);
		}
	}
	
	
    if(cnt>1){
    	flag=0;
	}
    if(cnt==1){
		if(vc.size()){
			flag=0;
		}
	}
    else if(vc.size() && vc.size()!=2){
    	flag=0;
	}

    int rt=-1;
    for(int i=1;i<=n;i++){
    	if(in[i]>0){
	        if(rt==-1){
	        	rt=find(i);
			}
	        else if(find(i)!=rt){
	        	flag=0;
			}
	    }
	}
		

    if(!flag){
		cout<<"-1\n";
		return;
	}
	int st;
    if(cnt==1){
    	st=S;
	}
    else if(vc.size()){
    	st=vc[0];
	}
    else {
        st=1;
        for(int i=1;i<=n;i++){
        	if(in[i]>0){
				st=i;
				break;
			}
		}
    }

    vector<pair<int,int> > ans;
	stack<pair<int,int> >stk;
    stk.push({st,0});

    while(stk.size()){
        int x=stk.top().first;
        while(p[x]<vec[x].size() && ck[vec[x][p[x]].second]){
        	p[x]++;
		}
        if(p[x]<vec[x].size()){
        	int v=vec[x][p[x]].first;
        	int id=vec[x][p[x]++].second;
        	ck[id]=1;
            stk.push(make_pair(v,0));
            if(to[v]!=0){
            	stk.push(make_pair(to[v],1));
			}
        }
		else{
            ans.push_back(stk.top());
            stk.pop();
        }
    }

	int sum=0;
    for (int i=1;i<=m;i++){
    	sum+=ck[i];
	}
    if(sum!=m){
		cout<<-1<<"\n";
		return;
	}

    reverse(ans.begin(),ans.end());
    while(ans.size() && ans.back().second){
    	ans.pop_back();
	}
    cout<<ans.size()<<"\n";
    for(int i=0;i<ans.size();i++){
    	cout<<ans[i].first<<' ';
	}
	cout<<"\n";
	return;
}
int T;
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	cin>>T;
    while(T--){
        solve();
    }
    return 0;
}
```
