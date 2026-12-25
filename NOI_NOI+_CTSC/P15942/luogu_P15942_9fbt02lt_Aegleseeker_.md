upd on 26.7.26：typo + 添加代码。

第一次做通信题人麻了。

显然对于每条对角线，恰会有一个位置损坏。因此一种朴素的想法是，将每个对角线填上要表示的字符。特别的，对于第一条和最后一条对角线只需取反即可，对于第二条和倒数第二条对角线，不妨将 $A$ 设成 $01$，$B$ 设成 $00$，最终看最终这两个位置的值是否相同即可。这样就可以做到 $L\le 2n-1$ 了。

一条对角线只维护 1-bit 信息也太杂鱼了，考虑维护尽量多的信息。注意到 $51=8^2-15+2$，这代表除了第一条和最后一条对角线之外，每条对角线我们都需要维护 $len-1$ 位的信息，留下一位污染。如果我们能判断出污染的路径轨迹，那么就好办了。但问题在于如何判断下一个被污染的位置是朝下的还是朝右的。

场上想到的办法是一条对角线只维护一半的信息，后一半对称过去，然后用 $1$ 至 $2$ 位来维护两侧的信息的奇偶性。具体来说，对于长度为奇数的对角线，前一半填信息，后一半对称过去，中间那位填什么取决于前一半信息的 $A$ 个数的奇偶性。直接对比两侧对称的信息即可，若两侧完全一致说明损坏的是中间那位；对于长度为偶数的对角线，基本与奇数一致，不过需要耗费中间两位。

显然这个做法也很杂鱼。还是考虑之前的问题，如何判断下一个被污染的位置是朝下的还是朝右的。注意到可能会被污染的这两个位置在对角线上是相邻的，因此可以考虑维护 对角线上的 **奇数位** 的奇偶性。

假如已经知道了目前的污染位置，对于下一条对角线先算一下奇数位奇偶性，如果和维护的答案位一致说明没往奇数位的位置污染，否则说明往偶数位污染了。这里为了防止污染的是存奇偶性那位，可以将这一位放在任一奇数位，这样就是符合逻辑的了。

```cpp
#include "Azzurro.h"
using namespace std;
vector<vector<int> > Azzurro(int n,int len,string s){
	vector<vector<int> > t;
	t.resize(n);
	for(int i=0;i<n;i++) t[i].resize(n);
	while(s.size()<n*n-(2*n-1)+2) s+="A";
	int tot=-1;
	for(int x=0;x<2*n-1;x++){
		if(x==0||x==2*n-2){
			t[x/2][x/2]=s[++tot]-'A';
			continue;
		}
		int pos=-1;
		for(int i=0;i<n;i++){
			int j=x-i;
			if(j<0||j>n-1) continue;
			if(i%2&&pos==-1) pos=i;
		}
		for(int i=0;i<n;i++){
			int j=x-i;
			if(j<0||j>n-1||i==pos) continue;
			t[i][j]=s[++tot]-'A';
			if(i%2) t[pos][x-pos]^=t[i][j];
		}
	}
	return t;
}
```

```cpp
#include "Bordeaux.h"
using namespace std;
string Bordeaux(int n,int len,vector<vector<int> > t){
	string s="";
	int posx=0,posy=0;
	for(int x=0;x<2*n-1;x++){
		if(x==0||x==2*n-2){
			t[x/2][x/2]^=1;
			s+=(t[x/2][x/2]+'A');
			continue;
		}
		int pos=-1,tmp=0;
		for(int i=0;i<n;i++){
			int j=x-i;
			if(j<0||j>n-1) continue;
			if(i%2&&pos==-1) pos=i;
			if(i%2&&i!=pos) tmp^=t[i][j];
		}
		if(t[pos][x-pos]!=tmp){
			if(posx%2) posy++;
			else posx++;
		}else{
			if(posx%2==0) posy++;
			else posx++;
		}
		t[posx][posy]^=1;
		for(int i=0;i<n;i++){
			int j=x-i;
			if(j<0||j>n-1||i==pos) continue;
			s+=(t[i][j]+'A');
		}
	}
	s=s.substr(0,len);
	return s;
}
```
