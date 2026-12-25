[![](https://cdn.luogu.com.cn/upload/image_hosting/l39k1a3b.png)](https://www.luogu.com.cn/problem/P6303)

~~也许我确实很蒻，但是你好像还是发现不了这图能点。~~

非常阴间的构造题，做了两天。

---

首先，我们注意到如果有一段连在一起的相同字母，我们一定不会傻到分开它们，所以我们可以把字符串压缩。比如，`aabbaaab` 可以被压缩成 `(a,2),(b,2),(a,3),(b,1)`，这里保留块的长度是因为这是道构造题。

首先先看看开头相同的情况，比如 `abababab......` 和
 `abababab......`。
 
我们取出上面字符串的前两个字符和下串的第一个字符交换，可以得到 `aababab......` 和 `abbababab......`。

化简得 `ababab......` 和 `abababab......`。

可以发现，我们成功的减少了两个字符。~~这是一个很大的进展！~~

但是不幸的，我们注意到最后会发生这种情况：`ab` 和 `abababab......`

这时候，你需要把下串的第一个字符直接插入到上串开头，得到 `ab` 和 `bababab......`。

这让我们非常火大，因为这时它们变成了首字母不同的串！

所以我们应该把这一步放到最开始去做，免得中间一大堆特判。

如果两个串首字母不同，比如 `ababab......` 和 `bababa......`。

那么非常显然的，我们可以交换两个长度为1的前缀，然后一次消掉两个。

甚好甚好，但是还有一种情况：`a` 和 `bababa......`。

这种情况，我们一次就只能消除一个，非常烦人，所以我们要让他从最开始就尽量平衡。

综上，算法流程：

1. 把两个字符串调整为首字母不同并且长度尽量平衡。
2. 直接开转，每次转一块。
3. 输出。
---
```cpp
#include<bits/stdc++.h>
using namespace std;
struct blk{
	bool c;
	int n;
};
string s,t;
vector<blk> v[2];
bool b;
void push(int w,blk b){
	if(!v[w].size()||v[w].back().c!=b.c){
		v[w].push_back(b);
	}else{
		v[w].back().n+=b.n;
	}
}
struct op{
	int x,y;
};
vector<op> ans;
void work(int x){
	if(!x)return;
	int l=0;
	blk t=v[0].back();
	v[0].pop_back();
	for(int i=x;i>0;i--){
		push(0,v[1][v[1].size()-i]);
		l+=v[1][v[1].size()-i].n;
	}
	ans.push_back({t.n,l});
	while(x--){
		v[1].pop_back();
	}
	push(1,t);
}
int main(){
	cin>>s>>t;
	reverse(s.begin(),s.end());
	reverse(t.begin(),t.end());
	for(char c:s){
		push(0,{c=='a',1});
	}
	for(char c:t){
		push(1,{c=='a',1});
	}
	//cout<<"hOi!\n";
	if(v[0].size()>v[1].size()){
		swap(v[0],v[1]);
		b=1;
	}
	if(v[0].back().c==v[1].back().c){
		if(((v[1].size()-v[0].size())&3)==3){
			work((v[1].size()-v[0].size()+1)/2);
		}
		push(0,{!v[0].back().c,0});
		work((v[1].size()-v[0].size()+1)/4*2+1);
	}else if(v[1].size()-v[0].size()>2){
		work((v[1].size()-v[0].size()+1)/4*2+1);
	}
	//cout<<"hOi!\n";
	//cout<<v[0][0].c<<" "<<v[0][1].c<<"\n"<<v[0][0].c<<"\n";
	while(v[0].size()>1||v[1].size()>1){
		//cout<<"Temmiy?\n";
		//cout<<v[0].size()<<" "<<v[1].size()<<"\n";
		work(1);
	}
	cout<<ans.size()<<"\n";
	for(auto [x,y]:ans){
		if(b)swap(x,y);
		cout<<x<<" "<<y<<"\n";
	}
}
```
