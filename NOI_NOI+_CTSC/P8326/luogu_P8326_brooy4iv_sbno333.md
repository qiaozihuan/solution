考虑先把循环找到，简单搜索即可。具体的，离散化，记录挡板上一个下一个左一个右一个，`vector` 即可。把每个挡板上下分别按照点，然后起始点随便找个方向开始搜索即可，细节很多。

我们发现每个挡板最多链接两个循环，这启示我们把每个循环变成点，挡板变成边连接两个循环。

考虑如果挡板之连接一个循环以及不连接循环咋办。

我们知道，如果一个循环的挡板个数不是 $8$ 的倍数必然无解。

考虑一张图，每个点度数都是 $2$ 的倍数，性质就是该图具有欧拉回路。

如果都是 $4$ 的倍数，则欧拉回路长度为 $2$ 的倍数，如果在回路上奇数黑，偶数白，那么每个位置连接恰好一个黑一个白，因此每个点黑白边个数一样。

如果是 $8$ 的倍数，则先上述黑白分类，然后黑边白边都满足上述，分别再跑一边就是 $4$ 色染色。

因此我们只要让图度数都是八的倍数即可。

考虑连一个虚电接管所有空度数，再加一些边来满足性质，然后跑欧拉就行。

```cpp
#include<bits/stdc++.h> 
using namespace std;
#define int long long
int x[1000009],y[1000009];
//0:/,1:\ 

bool c[1000009];
int ls[1000009];
int inn;
map<int,int> mp;
int p[1000009];
bool cmp1(int a,int b){
	return x[a]==x[b]?y[a]<y[b]:x[a]<x[b];
}
vector<int> xx[1000009],yy[1000009];
int px[1000009],py[1000009];
int vis[2][1000009];
bool hx[2000009];
void dfs1(bool s,int t,bool fx){//s:0 上，1下,fx:0上下,1左右 
	if(vis[s][t]){
		if(vis[s][t]<inn){
			hx[inn]=0;
			return;
		}
		return;
	}
	vis[s][t]=inn;
	if(!fx){
		if(s){
			if(px[t]-1>=0){
				//xx[x[t]][px[t]+1] 0 
				int g;
				g=xx[x[t]][px[t]-1];//向下 
				if(c[g]){
					dfs1(0,g,1);
				}else{
					dfs1(0,g,1);
				}
			}else{
				hx[inn]=0;
				return;	
			}
		}else{//向上 
			if(px[t]+1<xx[x[t]].size()){
				//xx[x[t]][px[t]+1] 0 
				int g;
				g=xx[x[t]][px[t]+1];
				if(c[g]){
					dfs1(1,g,1);
				}else{
					dfs1(1,g,1);
				}
			}else{
				hx[inn]=0;
				return;	
			}
		}
	}else{
		if(s){
			if(c[t]){//向左
				if(py[t]-1>=0){
					int g;
					g=yy[y[t]][py[t]-1];
					if(c[g]){
						dfs1(0,g,0);
					}else{
						dfs1(1,g,0);
					}
				}else{
					hx[inn]=0;
					return;
				}
			}else{//向右 
				if(py[t]+1<yy[y[t]].size()){
					int g;
					g=yy[y[t]][py[t]+1];
					if(c[g]){
						dfs1(1,g,0);
					}else{
						dfs1(0,g,0);
					}
				}else{
					hx[inn]=0;
					return;
				}
			}
		}else{
			if(c[t]){//向右 
				if(py[t]+1<yy[y[t]].size()){
					int g;
					g=yy[y[t]][py[t]+1];
					if(c[g]){
						dfs1(1,g,0);
					}else{
						dfs1(0,g,0);
					}
				}else{
					hx[inn]=0;
					return;
				}
			}else{//向左 
				if(py[t]-1>=0){
					int g;
					g=yy[y[t]][py[t]-1];
					if(c[g]){
						dfs1(0,g,0);
					}else{
						dfs1(1,g,0);
					}
				}else{
					hx[inn]=0;
					return;
				}
			}
		}
	}
}
vector<int> s[2000009];
vector<int> w[2000009];
bool bj[2000009];
int co[2000009];
int h[2000009];
bool c1[2000009];
bool lf;
void ola(int t){
	for(int i=h[t];i<s[t].size();i=h[t]){
		h[t]++;
		if(bj[w[t][i]]){
			//h[t]++;
			continue;
		}
		bj[w[t][i]]=1;
		ola(s[t][i]);
		c1[w[t][i]]=lf;
		lf^=1;
	}
}
void ola1(int t){
	for(int i=h[t];i<s[t].size();i=h[t]){
		h[t]++;
		if(bj[w[t][i]]||co[w[t][i]]){
			//h[t]++;
			continue;
		}
		bj[w[t][i]]=1;
		ola1(s[t][i]);
		c1[w[t][i]]=lf;
		lf^=1;
	}
}
void ola2(int t){
	for(int i=h[t];i<s[t].size();i=h[t]){
		h[t]++;
		if(bj[w[t][i]]||!co[w[t][i]]){
			//h[t]++;
			continue;
		}
		bj[w[t][i]]=1;
		ola2(s[t][i]);
		c1[w[t][i]]=lf;
		lf^=1;
		
	}
}
signed main(){
	int n;
	cin>>n;
	for(int i=1;i<=n;i++){
		cin>>x[i]>>y[i];
		char cc;
		cin>>cc;
		if(cc=='/'){
			c[i]=0;
		}else{
			c[i]=1;
		}
		if(!mp[x[i]]){
			mp[x[i]]=1;
			ls[++inn]=x[i];
		}
		if(!mp[y[i]]){
			mp[y[i]]=1;
			ls[++inn]=y[i];
		}
	}
	sort(ls+1,ls+1+inn);
	mp.clear();
	for(int i=1;i<=inn;i++){
		mp[ls[i]]=i;
	}
	for(int i=1;i<=n;i++){
		x[i]=mp[x[i]],y[i]=mp[y[i]];
		p[i]=i;
	}
	sort(p+1,p+1+n,cmp1);
	for(int i=1;i<=n;i++){
		xx[x[p[i]]].push_back(p[i]);
		px[p[i]]=xx[x[p[i]]].size()-1;
		yy[y[p[i]]].push_back(p[i]);
		py[p[i]]=yy[y[p[i]]].size()-1;
	}
	inn=0;
	for(int i=1;i<=n;i++){
		if(!vis[0][i]){
			++inn;
			hx[inn]=1;
			dfs1(0,i,0);
		}
	}
	for(int i=1;i<=n;i++){
		if(!vis[1][i]){
			++inn;
			hx[inn]=1;
			dfs1(1,i,0);
		}
	}
	mp.clear();
	int ggggg;
	ggggg=0;
	for(int i=1;i<=inn;i++){
		if(hx[i]){
			mp[i]=++ggggg;
		}
	}
	for(int i=1;i<=n;i++){
		vis[0][i]=mp[vis[0][i]];
		vis[1][i]=mp[vis[1][i]];
	}
	inn=ggggg;
	int gs;
	gs=inn;
	++inn;
	for(int i=1;i<=n;i++){
		if(!vis[0][i]){
			vis[0][i]=inn;
		}
		if(!vis[1][i]){
			vis[1][i]=inn;
		}
		s[vis[0][i]].push_back(vis[1][i]);
		s[vis[1][i]].push_back(vis[0][i]);
		w[vis[0][i]].push_back(i);
		w[vis[1][i]].push_back(i);
	}
	for(int i=1;i<=gs;i++){
		if(s[i].size()&7){
			cout<<-1<<endl;
			return 0;
		}
	}
	int zzzzz;
	zzzzz=n;
	while(s[inn].size()&7){
		s[inn].push_back(inn);
		s[inn].push_back(inn);
		w[inn].push_back(++zzzzz);
		w[inn].push_back(zzzzz);
	}
	for(int i=1;i<=inn;i++)
	ola(i);
	for(int i=1;i<=zzzzz;i++){
		co[i]=2*c1[i];
	}
	memset(bj,0,sizeof(bj));
	memset(h,0,sizeof(h));
	for(int i=1;i<=inn;i++)
	ola1(i);
	memset(bj,0,sizeof(bj));
	memset(h,0,sizeof(h));
	for(int i=1;i<=inn;i++)
	ola2(i);
	for(int i=1;i<=n;i++){
		co[i]^=c1[i];
		co[i]++;
		cout<<co[i]<<" ";
	}
	return 0;
}
```
