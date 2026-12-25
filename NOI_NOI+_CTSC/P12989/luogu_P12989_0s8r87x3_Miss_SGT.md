尝试找出一个万能序列。意思是其前缀异或和包含了所有二进制数。

手搓容易得出 $n=2$ 时的序列 $P_2$ 可以是：$11,01,11$。

尝试把这个拓展到 $P_4$。先考虑一些简单的情况。

如果把原串从中间分开，两部分相同，那整个的循环位移相当于两部分独立地循环位移。于是把 $P_2$ 中的每个数自己复制一遍，即 $1111,0101,1111$ 就能完成，我们称这个序列为 $P_4'$。

如果不是，假设四个位分别为 $a,b,c,d$，那我们想把 $x=a\oplus c,y=b\oplus d$ 都变成 $0$。发现可以把这两个数的问题看成 $n=2$ 的问题（变成 $0$ 或 $1$ 都是一样的），只需把 $P_2$ 中的每个数后面加两个 $0$ 就可以了，因为 $a,b,c,d$ 的循环位移相当于 $x,y$ 单独在位移。然后我们在每次操作后插入一个 $P_4'$ 就行了。

拓展到 $n=8$ 同理。

```cpp
#include<bits/stdc++.h>
using namespace std;
int T;
vector<string> S;
int main(){
	S.push_back("1");
	for(int k=1;k<=3;++k){
		vector<string> tmp;
		for(int j=0;j<=(int)S.size();++j){
			for(auto s:S) tmp.push_back(s+s);
			if(j<(int)S.size()){
				auto s=S[j];
				for(int l=0;l<(1<<(k-1));++l) s+='0';
				tmp.push_back(s);
			}
		}
		S=tmp;
	}
	cin>>T;
	while(T--){
		for(auto s:S){
			cout<<s<<endl;
			int x;cin>>x;
			if(!x) break;
		}
	}
	return 0;
}


```
