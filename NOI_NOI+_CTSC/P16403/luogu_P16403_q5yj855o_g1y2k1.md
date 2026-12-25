~~最开始看到题目“$1$ 移动……$2$ 吃子……按上述规则连续移动任意次”这一句还以为炮放下去后不能吃子，所以直接去搜与将在一条线上的隔的最近的卒远离将的一侧有没有空位去判断能否打到，提交了 $n$ 次都没过，后来才想到炮在移动和吃子两个规则下“移动”任意次能打到将就行了。~~

因为懒于思考更好的查找子结构的方法，干脆就用许多的 `if` 和 `switch` 代替一下。
代码有很多重复以及可以优化的地方，所以重点还是看一下思路，代码可以由各位高手自行改写。

### 思路：

因为玩过象棋，所以不妨用象棋的思维去想这道题。
炮打子必有炮架子，所以显然若将所在 $x$ 和 $y$ 没有任何卒做炮架子，一定打不到。
但这个题显然不可能简单到判断四周没有子就输出 $\texttt{NO}$，有子就输出 $\texttt{YES}$ 这么简单。

现实的象棋中，炮有一个炮碾丹砂的棋——炮在将所在的底线左右乱打，将这种情形运用到这道题的棋盘上，可以想到一条线上的子就可以被“炮碾丹砂”，最后打到只剩一个子（此时这条线上没有炮架）。

但却存在一种“困毙”的情况，炮打到某一处动不了——两边有炮架子却没有子供炮打出去，闷死在几个子之间了。

要限制炮的行动，让炮永远困在一个地方，只能使炮的位置满足以下特点：

1. 炮的上下左右都**紧贴**着卒。

2. 炮所在 $x$ 和 $y$ 都**有且仅有**紧贴的这几个卒（即外面没有子给它打出去）。

（曾设想过有一大列卒“墙”打出炮前进的道路，但因为棋盘是无限大的，炮无论如何都可以绕到合适的位置打串）

那么在炮打出去之前，必然有一行、一列上都**有且仅有 $3$ 个紧贴的卒**（$2$ 个紧贴或 $4$ 个紧贴或 $3$ 个但中间有空都会被炮打穿）并且它们都以一个可以被炮达到的卒为中心构成十字，炮一旦打进这个十字的中心就会“困毙”。

显然，若将在十字边缘上的任何一个位置都是安全的。
但炮有没有“破阵”的方法呢？

只要打到了十字边上的卒（利用别的远处的卒当炮架子），那么就可以打到将：

![炮如何通过其它卒破掉十字结构](https://cdn.luogu.com.cn/upload/image_hosting/n5kemhyn.png)

但打不到边上的卒难道只有所在的那一行或列没有其它炮架子这一种情况吗？
不妨让这个边上的卒成为另一个“打不到的将”，成为另一个十字的边缘，让子结构进行**延伸**，使这个子同样满足打不到的情况。
同时一定要保证整个大的结构**最外层的子不能被打到**：

![十字结构的延伸](https://cdn.luogu.com.cn/upload/image_hosting/jrlszg08.png)

### 总结：

对于任何子（卒或将），打不到的情况有两种：

1. 四周均没有子作为炮架子。

2. 成为上述由 $1$ 个或多个十字构成的结构的最外围部分（不是中心的位置）。

所以用代码分情况判断即可。
:::info[代码]
```cpp
#include<bits/stdc++.h>
using namespace std;
using ll=long long;
set<array<ll,2>> xy;//vector容易超时
set<array<ll,2>> xy2;
unordered_map<ll,set<ll>> row;//避免每次都遍历所有子查找
unordered_map<ll,set<ll>> col;
vector<array<ll,2>> t;
ll n,x,y;
string no="NO\n";
string yes="YES\n";
string buf;//不要大量cout容易输出混乱，建议用字符串储存最后统一输出
void make_rc(){//初始化行和列对应的卒
	row.clear();
	col.clear();
	for(const auto& k:xy){
		col[k[0]].insert(k[1]);
		row[k[1]].insert(k[0]);
	}
}
inline bool nothing(){//判断四周无子（最简单的情况）
	if(row[y].size()==1&&col[x].size()==1) return true;//判断卒是否都不在和将相同的x和y上
	return false;
}
inline bool y_three(ll c,ll d){//y相等的一行上是否3个卒紧贴，参数是中心的坐标
	auto it=row.find(d);
	if(it==row.end()) return false;
	const auto& s=it->second;
	if(s.size()==3&&*s.begin()==c-1&&*s.rbegin()==c+1)
		return true;
	return false;
}
inline bool x_three(ll c,ll d){//x相等的一列上是否3个卒紧贴，参数是中心的坐标
	auto it=col.find(c);
	if(it==col.end()) return false;
	const auto& s=it->second;
	if(s.size()==3&&*s.begin()==d-1&&*s.rbegin()==d+1)
		return true;
	return false;
}
inline bool fp(ll c,ll d){//判断一个位置是否存在棋子
	return xy.count({c,d});
}
inline bool f2p(ll c,ll d){//判断十字边缘的子在那一列上是否有炮架
	auto it=col.find(c);
	if(it==col.end()) return false;
	const auto& s=it->second;
	if(s.size()==1&&s.count(d)) return true;
	return false;
}
inline bool f3p(ll c,ll d){//判断十字边缘的子在那一行上是否有炮架
	auto it=row.find(d);
	if(it==row.end()) return false;
	const auto& s=it->second;
	if(s.size()==1&&s.count(c)) return true;
	return false;
}
bool solve(ll c,ll d,array<ll,2> qq){//这里用一个很繁琐的switch-case表示将的相对位置（在十字的哪个方向） 
	for(const auto& i:qq){//0123就如同4个象限，表示整个结构“指向”的方向是西北、东北、东南还是西南
		switch(i){
			case 0:
				if(!(f2p(c+1,d)&&f3p(c,d-1))) break;
				for(ll i=c,j=d;true;i--,j++){
					if(x_three(i,j)&&y_three(i,j)) continue;
					else{
						if(f2p(i,j-1)&&f3p(i+1,j)) return true;
						break;
					}
					break;
				}
				break;
			case 1:
				if(!(f2p(c-1,d)&&f3p(c,d-1))) break;
				for(ll i=c,j=d;true;i++,j++){
					if(x_three(i,j)&&y_three(i,j)) continue;
					else{
						if(f2p(i,j-1)&&f3p(i-1,j)) return true;
						break;
					}
					break;
				}
				break;
			case 2:
				if(!(f2p(c-1,d)&&f3p(c,d+1))) break;
				for(ll i=c,j=d;true;i++,j--){
					if(x_three(i,j)&&y_three(i,j)) continue;
					else{
						if(f2p(i,j+1)&&f3p(i-1,j)) return true;
						break;
					}
					break;
				}
				break;
			case 3:
				if(!(f2p(c+1,d)&&f3p(c,d+1))) break;
				for(ll i=c,j=d;true;i--,j--){
					if(x_three(i,j)&&y_three(i,j)) continue;
					else{
						if(f2p(i,j+1)&&f3p(i+1,j)) return true;
						break;
					}
					break;
				}
				break;
		}
	}
	return false;
}
bool small(){//判断将所在方向
	int c=0;
	bool d=0;
	bool e[4]={fp(x-1,y),fp(x+1,y),fp(x,y-1),fp(x,y+1)};
	for(const auto& i:e){
		if(i) c++;
	}
	if(c==1){
		if(e[0]) return solve(x-1,y,{0,3});
		if(e[1]) return solve(x+1,y,{1,2});
		if(e[2]) return solve(x,y-1,{2,3});
		if(e[3]) return solve(x,y+1,{0,1});
	}
	return false;
}

int deal(){//逐个情况分析
	string r2=no;
	if(nothing()){
		buf+=no;
		return 0;
	}
	//left left左倾 将在左（栅栏状） 
	if(!fp(x-1,y)&&fp(x,y+1)&&!fp(x,y-1)&&fp(x+1,y)){//根据中心点的坐标向斜上方或斜下方进行搜索
		for(ll i=x+1,j=y;true;i--,j++){//up
			if(x_three(i,j)&&y_three(i,j)) continue;
			else{//遇到结构边缘
				if(f2p(i,j-1)&&f3p(i+1,j)) r2=no;
				else{
					buf+=yes;
					return 0;
				}
			}
			break;
		}
		for(ll i=x+1,j=y;true;i++,j--){//down
			if(x_three(i,j)&&y_three(i,j)) continue;
			else{
				if(f2p(i,j+1)&&f3p(i-1,j)) r2=no;
				else{
					buf+=yes;
					return 0;
				}
			}
			break;
		}
		if(r2==no) {
			buf+=no;
			return 0;
		}
	}
	//left right
	if(!fp(x+1,y)&&fp(x,y-1)&&!fp(x,y+1)&&fp(x-1,y)){
		for(ll i=x-1,j=y;true;i--,j++){//up
			if(x_three(i,j)&&y_three(i,j)) continue;
			else{
				if(f2p(i,j-1)&&f3p(i+1,j)) r2=no;
				else{
					buf+=yes;
					return 0;
				}
			}
			break;
		}
		for(ll i=x-1,j=y;true;i++,j--){//down
			if(x_three(i,j)&&y_three(i,j)) continue;
			else{
				if(f2p(i,j+1)&&f3p(i-1,j)) r2=no;
				else{
					buf+=yes;
					return 0;
				}
			}
			break;
		}
		if(r2==no) {
			buf+=no;
			return 0;
		}
	}
	//right right
	if(!fp(x+1,y)&&fp(x,y+1)&&!fp(x,y-1)&&fp(x-1,y)){
		for(ll i=x-1,j=y;true;i++,j++){//up
			if(x_three(i,j)&&y_three(i,j)) continue;
			else{
				if(f2p(i,j-1)&&f3p(i-1,j)) r2=no;
				else{
					buf+=yes;
					return 0;
				}
			}
			break;
		}
		for(ll i=x-1,j=y;true;i--,j--){//down
			if(x_three(i,j)&&y_three(i,j)) continue;
			else{
				if(f2p(i,j+1)&&f3p(i+1,j)) r2=no;
				else{
					buf+=yes;
					return 0;
				}
			}
			break;
		}
		if(r2==no) {
			buf+=no;
			return 0;
		}
	}
	//right left
	if(!fp(x-1,y)&&fp(x,y-1)&&!fp(x,y+1)&&fp(x+1,y)){
		for(ll i=x+1,j=y;true;i++,j++){//up
			if(x_three(i,j)&&y_three(i,j)) continue;
			else{
				if(f2p(i,j-1)&&f3p(i-1,j)) r2=no;
				else{
					buf+=yes;
					return 0;
				}
			}
			break;
		}
		for(ll i=x+1,j=y;true;i--,j--){//down
			if(x_three(i,j)&&y_three(i,j)) continue;
			else{
				if(f2p(i,j+1)&&f3p(i+1,j)) r2=no;
				else{
					buf+=yes;
					return 0;
				}
			}
			break;
		}
		if(r2==no) {
			buf+=no;
			return 0;
		}
	}
	if(small()){
		buf+=no;
		return 0;
	}
	buf+=yes;
	return 0;
}
int main() {
	ios::sync_with_stdio(false);
    cin.tie(nullptr);
    ll a,q,w;
    cin>>a;
    for(ll i=0;i<a;++i){
    	cin>>n>>x>>y;
    	for(int j=0;j<n;j++){
    		cin>>q>>w;
    		xy.insert({q,w});
		}
		xy2=xy;//这个用来查找卒（不包括将）
		xy.insert({x,y});//这个包含将，因为将也能做炮架
		make_rc();
		if(n==0) buf+=no;//一个卒没有显然不能打到
		else deal();
		xy.clear();
		xy2.clear();
	}
	cout<<buf;//统一输出
	return 0;
}
```
:::
