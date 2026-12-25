大约这的确是一道好题。

你有一个玩具，是一个 $n \times m$ 大小的网格，里面有一些黑色和白色的滑块。滑块只能水平或者竖直滑动。

每次你可以选定一条边的方向并让所有滑块朝着那条边的方向滑动最远距离。（突然想到一个小玩具，就是你可以倾斜一个盒子来用重力让一个小球走迷宫，修改重力大概就是这个样子）

求 $K$ 次操作之后你的玩具内滑块的分布情况。

我们一步步分析这个题。

**考虑有没有没用的操作。**

不难发现是有的。

我们把向上和向下归为第一类，往左和往右归为第二类。

如果相邻的两个操作是同一类，只保留后一个操作。

**在此之后**，如果相邻的三个操作中，第一个和第三个相同，并且中间的第二个和另外两个不是一类，只保留前两个。

于是我们维护一个栈来保留有用的操作作为新的操作序列。

**考虑有用的操作序列有没有什么性质。**

不难发现，此时没有相邻两个同类的操作了，也没有两个相同的操作中间只加了一个操作。所以在有用的操作当中必定在 $O(1)$ 步后上下左右在连续的四个操作中分布，并且两类操作是交替分布的。我们称其为“转圈”。（比如“上左下右”）

自然，两类操作各有两种，并且交替分布的位置的奇偶性有两种，所以分布类型一共只有八种。

注意到不同种类的“转圈”的处理顺序和结果无关，所以只要对这八种转圈分开做就好。（之前认为只有一种循环，发现好像是这样，但是因为不明原因假掉，大概是其他地方，保险起见写了八种转圈）。

有一个性质，如果此时滑块都在角落里（大概是一个联通块状物），在转一整圈四个操作后其轮廓是不变的。

轮廓不变，滑块（有效点数）不变，所以这个“转圈”实质上就是一个置换操作。

那么大方向上就可以考虑如何实现了。

首先简化操作序列使其全部是有效操作。

首先跑前面的 $O(1)$ 步，只要两类操作都出现过，并且没做过的操作数量是 $4$ 的倍数就好。

考虑中间的环。（对于八种转圈统计次数分开操作，不过转圈类型不存在的就不用考虑了）此时所有滑块都已经在角落里了，转一圈就可以直接确定置换内容。

就和跑前面一样，只要记录坐标。

确定转一圈的置换后，转几圈就是容易的。设圈数是 $R$。

我们把数据范围内的每个点的 $2$ 的整数次方步求出来，对 $R$ 倍增就行了。

时间复杂度大概是 $O(k+nm\log k)$，但是前面那个 $k$ 应该是跑不满，反正最后跑得比较快……

将近 5KB 的代码连写带调花了半天，也太不牛了。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
string str,opt;
const int N=505;
typedef pair<int,int> pii;
pii MP[N][N];
vector<pii>VEC[N];
char mp[N][N],mt[N][N],Ans[N][N];
int n,m,k; 
pii nxt[N][N][18];
string ROT[9]={"HAPPY_BIRTHDAY_CHIFAN","GLDP","GPDL","DPGL","DLGP","LDPG","PDLG","PGLD","LGPD"};
unordered_map<string,int>hsh;
bool Clarify(char x){
	if(x=='G'||x=='D')return 0;
	return 1;
}
vector<char>vec[N];
int CNT[9];
void UP(){
	for(int i=1;i<=m;++i)vec[i].clear(),VEC[i].clear();
	for(int j=1;j<=m;++j){
		for(int i=1;i<=n;++i){
			if(mp[i][j]=='B')vec[j].push_back('B');
			if(mp[i][j]=='C')vec[j].push_back('C');
			if(MP[i][j]!=make_pair(0ll,0ll)){
				VEC[j].push_back(MP[i][j]);
			}
			mp[i][j]='.';MP[i][j]={0,0};
		}
	}
	for(int j=1;j<=m;++j){
		for(int i=0;i<(int)vec[j].size();++i){
			mp[i+1][j]=vec[j][i];
			MP[i+1][j]=VEC[j][i];
		}
	}
}
void DOWN(){
	for(int i=1;i<=m;++i)vec[i].clear(),VEC[i].clear();
	for(int j=1;j<=m;++j){
		for(int i=1;i<=n;++i){
			if(mp[i][j]=='B')vec[j].push_back('B');
			if(mp[i][j]=='C')vec[j].push_back('C');
			if(MP[i][j]!=make_pair(0ll,0ll)){
				VEC[j].push_back(MP[i][j]);
			}
			mp[i][j]='.';MP[i][j]={0,0};
		}
	}
	for(int j=1;j<=m;++j){
		int o=vec[j].size();
		for(int i=0;i<(int)vec[j].size();++i){
			mp[n-o+i+1][j]=vec[j][i];
			MP[n-o+i+1][j]=VEC[j][i];
		}
	}
}
void LEFT(){
	for(int i=1;i<=n;++i)vec[i].clear(),VEC[i].clear();
	for(int i=1;i<=n;++i){
		for(int j=1;j<=m;++j){
			if(mp[i][j]=='B')vec[i].push_back('B');
			if(mp[i][j]=='C')vec[i].push_back('C');
			if(MP[i][j]!=make_pair(0ll,0ll)){
				VEC[i].push_back(MP[i][j]);
			}
			mp[i][j]='.';MP[i][j]={0,0};
		}
	}
	for(int i=1;i<=n;++i){
		for(int j=0;j<(int)vec[i].size();++j){
			mp[i][j+1]=vec[i][j]; 
			MP[i][j+1]=VEC[i][j];
		}
	}
}
void RIGHT(){
	for(int i=1;i<=n;++i)vec[i].clear(),VEC[i].clear();
	for(int i=1;i<=n;++i){
		for(int j=1;j<=m;++j){
			if(mp[i][j]=='B')vec[i].push_back('B');
			if(mp[i][j]=='C')vec[i].push_back('C');
			if(MP[i][j]!=make_pair(0ll,0ll)){
				VEC[i].push_back(MP[i][j]);
			}
			mp[i][j]='.';MP[i][j]={0,0};
		}
	}
	for(int i=1;i<=n;++i){
		int o=vec[i].size(); 
		for(int j=0;j<(int)vec[i].size();++j){
			mp[i][m-o+j+1]=vec[i][j]; 
			MP[i][m-o+j+1]=VEC[i][j];
		}
	}
}
signed main(){
	ios::sync_with_stdio(false);cin.tie(0),cout.tie(0);
	cin>>n>>m;
	for(int i=1;i<=n;++i){
		for(int j=1;j<=m;++j){
			cin>>mp[i][j];mt[i][j]=mp[i][j];
			if(mp[i][j]!='.')MP[i][j]={i,j};
		}
	}
	cin>>k;cin>>str;k=str.size();str=" "+str;
	stack<char>stk;
	for(int i=1;i<=k;++i){
		stk.push(str[i]);
		if(stk.size()>=2){
			char p2=stk.top();stk.pop();
			char p1=stk.top();stk.pop();
			if(Clarify(p1)!=Clarify(p2))stk.push(p1);
			stk.push(p2);
		}
		if(stk.size()>=3){
			char p3=stk.top();stk.pop();
			char p2=stk.top();stk.pop();
			char p1=stk.top();stk.pop();
			stk.push(p1);stk.push(p2);
			if(p1==p3 && Clarify(p2)!=Clarify(p1))continue;
			stk.push(p3);
		}
	}
	while(!stk.empty()){
		opt.push_back(stk.top());stk.pop();
	}
	reverse(opt.begin(),opt.end());
	k=opt.size();
	opt=" "+opt;
	bool f0=0,f1=0;
	int pos=-1;
	for(int i=1;i<=k;++i){
		char S=opt[i];
		if(S=='G')UP();
		if(S=='D')DOWN();
		if(S=='L')LEFT();
		if(S=='P')RIGHT();
		if(Clarify(S))f1=1;
		else f0=1;
		if(i<k && i%4==k%4 && f0 && f1){pos=i;break;}
	}//DPGL 
	if(pos==-1){
		for(int i=1;i<=n;++i){
			for(int j=1;j<=m;++j){
				cout<<mp[i][j];
			}cout<<'\n';
		}
		return 0;
	}
	for(int i=1;i<=8;++i)hsh[ROT[i]]=i;
	for(int i=pos;i<=k;i+=4){
		string S="";
		S+=opt[i+1],S+=opt[i+2],S+=opt[i+3],S+=opt[i+4];
		++CNT[hsh[S]];
	}
	for(int ITEM=1;ITEM<=8;++ITEM){
		if(!CNT[ITEM])continue;
		for(int i=1;i<=n;++i){
			for(int j=1;j<=m;++j){
				mt[i][j]=mp[i][j];
				if(mp[i][j]!='.')MP[i][j]={i,j};
				else MP[i][j]={0,0};
			}
		}
		mt[0][0]='.';
		for(int i=1;i<=4;++i){
			char S=ROT[ITEM][i-1];
			if(S=='G')UP();
			if(S=='D')DOWN();
			if(S=='L')LEFT();
			if(S=='P')RIGHT();		
		}
		for(int i=1;i<=n;++i){
			for(int j=1;j<=m;++j){
				if(MP[i][j].first==0 && MP[i][j].second==0)nxt[i][j][0]={i,j};
				else nxt[MP[i][j].first][MP[i][j].second][0]={i,j};
			}
		}
		int cyc=CNT[ITEM];
		for(int i=1;(1<<i)<=cyc;++i){
			for(int x=1;x<=n;++x){
				for(int y=1;y<=m;++y){
					nxt[x][y][i]=nxt[nxt[x][y][i-1].first][nxt[x][y][i-1].second][i-1];
				}
			}
		}
		for(int x=1;x<=n;++x){
			for(int y=1;y<=m;++y){
				int curx=x,cury=y,cur=cyc;
				for(int i=20;i>=0;--i){
					if((1<<i)>cur)continue;
					cur-=(1<<i);
					int X=curx,Y=cury;
					curx=nxt[X][Y][i].first,cury=nxt[X][Y][i].second;
				}
				Ans[curx][cury]=mt[x][y];
			}
		}
	}
	for(int x=1;x<=n;++x){
		for(int y=1;y<=m;++y){
			if(!Ans[x][y])Ans[x][y]='.';
			cout<<Ans[x][y];
		}
		cout<<'\n';
	}
	return 0;
}
//Written By ZHONGZIJIE0608
//HAPPY NEW YEAR
```
