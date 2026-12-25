# [题目传送门](https://www.luogu.com.cn/problem/P3342)

# 思路：
不用建水晶立方体，因为发光水晶的方向都要枚举一遍，只需知道发光水晶每个方向有哪些水晶就可以了。

对于一个发光水晶，将它连接的水晶标号，从该水晶 bfs，若某水晶在相同步数下被访问过两次，那么它必然不是某一方向的直线上的。每个点的标号为最先访问到它的点的标号。这样可以整出发光水晶每个方向的水晶。时间复杂度 $O(n\times a^3)$。

之后把每个发光水晶朝向枚举一遍，复杂度 $O(6^n\times a)$。

代码如下：
```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
const int N=1e6+10;
const int INF=0x3f3f3f3f;
int n,r,mk[N],val[N],que[N],mark[N],tot_val,Max,Min=INF;
vector<int>son[N],rt,ft[8][6];
bool is_used[N];
char c;
void dfs(int x){
	if(x==(int)rt.size()){
		Max=max(Max,tot_val);
		Min=min(Min,tot_val);
		return;
	}
	vector<int> sta;
	for(int q=0;q<=5;q++){
		sta.clear();
		for(int w=0;w<=(int)ft[x][q].size()-1;w++){
			int y=ft[x][q][w];
			if(!is_used[y]){
				sta.push_back(y);
				is_used[y]=1;
				tot_val+=val[y];
			}
		}
		dfs(x+1);
		for(int w=0;w<=(int)sta.size()-1;w++){
            is_used[sta[w]]=0;
            tot_val-=val[sta[w]];
        }
		if(ft[x][q].size()==0){
            return;
        }
	}
}
signed main(){
	cin>>n;
	for(int q=1;q<=n*n*n;q++){
		cin>>val[q];
		if(!val[q]){
            rt.push_back(q);
        }
		while(1){
			r=0;
			while(c=getchar(),c<48);
			do{
                r=(r<<1)+(r<<3)+(c^48);
            }while(c=getchar(),c>47);
			son[q].push_back(r);
			if(c=='\n'||c=='\r'){
                break;
            }
		}
	}
	for(int q=0;q<=(int)rt.size()-1;q++){
		int l=0,r=0,now=rt[q];
		mk[now]=-1;
		for(int w=0;w<=(int)son[now].size()-1;w++){
            mk[son[now][w]]=w+1;
            mark[son[now][w]]=1;
            que[++r]=son[now][w];
        }
		while(l<r){
			int nw=que[++l];
			for(int w=0;w<=(int)son[nw].size()-1;w++){
				int to=son[nw][w];
				if(mk[to]==0){
                    mk[to]=mk[nw];
                    mark[to]=mark[nw]+1;
                    que[++r]=to;
                }else if(mark[to]==mark[nw]+1){
                    is_used[to]=1;
                }
			}
		}
		for(int w=1;w<=r;w++){
			if(!is_used[que[w]]){
                ft[q][mk[que[w]]-1].push_back(que[w]);
            }
			is_used[que[w]]=0;
			mk[que[w]]=0;
            mark[que[w]]=0;
		}
		mk[now]=0;
        mark[now]=0;
	}
	dfs(0);
	cout<<Min<<" "<<Max<<endl;
	return 0;
}
```
完结撒花~
