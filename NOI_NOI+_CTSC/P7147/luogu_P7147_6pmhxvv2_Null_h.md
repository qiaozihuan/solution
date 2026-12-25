## 前言

学会了玩德州扑克，三国杀和麻将，OIer 强的可怕。

目前最短解，其实还可以凹，但是懒。

## 思路

大模拟很多时候区别于其他题，不那么关注时间，偏重考验编码的复杂程度，所以主要讲代码结构上的优化。

拆解游戏过程，我们发现很容易把它分成某个人摸牌再出牌的若干回合。

所以主体函数只有一个：
```cpp
work(int x,int fl)
```
x 为当前用户编号，fl 标记是否需要抽牌，这个函数处理一个回合。

在这个大框架下继续扩展。

首先需要一个出牌函数：
```cpp
void get(int x){
	if(h.empty()){
		cout<<"DRAW";
		exit(0);
	}
	int y=h.back();
	cout<<cc[x]<<" IN "<<to[y]<<'\n';
	c[x][y]++;
	h.pop_back();
}
```
h 是牌堆，需要注意的是小规模数据下使用桶更方便。

最困难的地方在于如何找到和牌距离和需要打出的牌。

一个比较聪明的观察是这些距离的不同点只在于最终组成的面子的个数，而和牌距离是最少需要添加的牌的个数。

我们考虑使用 dp，$f_{i,j,k,x,y}$ 表示考虑到第 $i$ 种，$j$ 个面子，$k$ 个对子，$x$ 个半顺，$y$ 个单顺。（注：半顺和单顺都指的是未来将会成为顺子的牌组）,转移的时候枚举第 $i$ 种牌需要用多少个，和当前手牌中的个数对比就可以知道是否需要增加距离。

还有个问题是如何找到需要下次需要出的牌，诚然，我们可以枚举每个可能打出的牌后算打出后的距离，但是还存在更智慧的做法：

考虑打出的牌在 dp 过程中代表什么，当某个牌没有被用完时，它就是可以被打出的，于是可以对每个状态记录一下可以被打出的编号最大的牌，dp 的时候同步维护。
```cpp
void trans(int &x,int &y,int a,int b){
	if(x>a||x==a&&b>y)x=a,y=b;
}
#define cur [i][j][k][x][y];
pair<int,int> dp(int p,int w){
	memset(f,0x3f,sizeof(f)),memset(s,0,sizeof(s));
	f[0][0][0][0][0]=0;
	fo(i,0,33){
		fo(j,0,w){
			fo(k,0,1){
				fo(x,0,2){
					fo(y,0,2){
						if(j+x+y>w)continue;
						int now=f cur;
						if(now>8)continue;
						int b=c[p][i+1];
						fo(a,x+y,4){
							int ff=now,yy=s cur;
							if(b>a)yy=i+1;
							if(a>b)ff=now+a-b;
							int r=a-x-y;
							if(r<=2)trans(f[i+1][j+x][k][y][r],s[i+1][j+x][k][y][r],ff,yy);
							if(r>=2&&!k)trans(f[i+1][j+x][1][y][r-2],s[i+1][j+x][1][y][r-2],ff,yy);
							if(r>=3&&j+x+1+y+r-3<=w)trans(f[i+1][j+x+1][k][y][r-3],s[i+1][j+x+1][k][y][r-3],ff,yy);
						}
						if(!(i%9)||i>=27)break; 
					}
					if(!(i%9)||i>=27)break; 
				}
			}
		}
	}
	return {f[34][w][1][0][0],s[34][w][1][0][0]};
}
```
碰，吃，荣和均只需要写成函数形式，这是简单的。

注意吃和碰会修改需要的面子数，注意维护。

接下来是一些小技巧：

for 循环较多的情况下建议使用宏定义。

灵活应用函数可以减少大量重复，可以让主体部分有更清晰的结构。

信息能存则存，便于减少分讨（例如 reverse 操作）。

## 完整代码
```cpp
#include <bits/stdc++.h>
using namespace std;
string to[44]={"","1M","2M","3M","4M","5M","6M","7M","8M","9M","1P","2P","3P","4P","5P","6P","7P","8P","9P","1S","2S","3S","4S","5S","6S","7S","8S","9S","E","S","W","N","B","F","Z","DOUBLE","REVERSE","PASS"};
map<string,int> num;
#define fo(i,x,y) for(int i=(x);i<=(y);i++)
#define foo(i) for(int i=nxt[x];i!=x;i=nxt[i])
vector<int> h;
int nxt[4],fr[4],c[4][44],f[44][5][5][5][5],s[44][5][5][5][5],ss[4];//第i种，j个面子，k个对子，x个半顺，y个单顺
char cc[4];
void get(int x){
	if(h.empty()){
		cout<<"DRAW";
		exit(0);
	}
	int y=h.back();
	cout<<cc[x]<<" IN "<<to[y]<<'\n';
	c[x][y]++;
	h.pop_back();
}
void ot(int x,int y){
	cout<<cc[x]<<" OUT "<<to[y]<<'\n';
}
void trans(int &x,int &y,int a,int b){
	if(x>a||x==a&&b>y)x=a,y=b;
}
#define cur [i][j][k][x][y];
pair<int,int> dp(int p,int w){
	memset(f,0x3f,sizeof(f)),memset(s,0,sizeof(s));
	f[0][0][0][0][0]=0;
	fo(i,0,33){
		fo(j,0,w){
			fo(k,0,1){
				fo(x,0,2){
					fo(y,0,2){
						if(j+x+y>w)continue;
						int now=f cur;
						if(now>8)continue;
						int b=c[p][i+1];
						fo(a,x+y,4){
							int ff=now,yy=s cur;
							if(b>a)yy=i+1;
							if(a>b)ff=now+a-b;
							int r=a-x-y;
							if(r<=2)trans(f[i+1][j+x][k][y][r],s[i+1][j+x][k][y][r],ff,yy);
							if(r>=2&&!k)trans(f[i+1][j+x][1][y][r-2],s[i+1][j+x][1][y][r-2],ff,yy);
							if(r>=3&&j+x+1+y+r-3<=w)trans(f[i+1][j+x+1][k][y][r-3],s[i+1][j+x+1][k][y][r-3],ff,yy);
						}
						if(!(i%9)||i>=27)break; 
					}
					if(!(i%9)||i>=27)break; 
				}
			}
		}
	}
	return {f[34][w][1][0][0],s[34][w][1][0][0]};
}
void work(int x,int fl);
void ron(int x,int y){
	c[x][y]++;
	if(!dp(x,ss[x]).second){
		cout<<cc[x]<<" RON"<<'\n'<<cc[x]<<" WIN";
		exit(0);
	}
	c[x][y]--;
}
bool pon(int x,int y){
	if(c[x][y]<2)return 0;
	int re=dp(x,ss[x]).first;
	c[x][y]-=2;
	if(dp(x,ss[x]-1).first<re){
		ss[x]--;
		cout<<cc[x]<<" PONG";
		fo(i,1,3)cout<<' '<<to[y];
		cout<<'\n';
		work(x,0);
		return 1;
	}
	c[x][y]+=2;
	return 0;
}
bool chow(int x,int y){
	int re=dp(x,ss[x]).first;
	for(int i=y;i>=max(y-2,1);i--){
		if(i>25||(i-1)%9+1!=i%9||i%9+1!=(i+1)%9)continue;
		c[x][i]--,c[x][i+1]--,c[x][i+2]--,c[x][y]++;
		if(c[x][i]>=0&&c[x][i+1]>=0&&c[x][i+2]>=0&&re>dp(x,ss[x]-1).first){
			cout<<cc[x]<<" CHOW";
			ss[x]--;
			fo(j,0,2)cout<<' '<<to[i+j];
			cout<<'\n';
			work(x,0);
			return 1;
		}
		c[x][i]++,c[x][i+1]++,c[x][i+2]++,c[x][y]--;
	}
	return 0;
}
void work(int x,int fl){
	if(fl)get(x);
	if(c[x][37]){
		c[x][37]--;
		cout<<cc[x]<<" OUT "<<to[37]<<' '<<cc[nxt[x]]<<'\n';
		work(nxt[nxt[x]],1);
		return;
	}else if(c[x][36]){
		c[x][36]--;
		ot(x,36);
		fo(i,0,3)swap(nxt[i],fr[i]);
	}else if(c[x][35]){
		c[x][35]--;
		ot(x,35);
		work(x,1);
		return;
	}else{
		int y=dp(x,ss[x]).second;
		c[x][y]--;
		if(!y){
			cout<<cc[x]<<" SELFDRAWN\n"<<cc[x]<<" WIN";
			exit(0);
		}
		ot(x,y);
		foo(i)ron(i,y);
		foo(i){
			if(pon(i,y))return;
		}
		int xx=nxt[x];
		if(y<=27&&chow(xx,y))return;
	}
	work(nxt[x],1);
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	fo(i,1,37)num[to[i]]=i;
	fo(i,1,148){
		string s;
		cin>>s;
		h.push_back(num[s]);
	}
	reverse(h.begin(),h.end());
	fo(i,0,3){
		ss[i]=4;
		cc[i]='A'+i;
		nxt[i]=(i+1)%4;
		fr[i]=(i+3)%4;
	}
	fo(i,0,51)get(i%4);
	work(0,1);
	return 0;
}
```
