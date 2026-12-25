指令集正赛根本没法用，其他题解都是线段树套 `bitset` 也不是那么好写，我就来一篇类似指令集的压成 `unsigned __int128` 的吧。

不难发现 $2^m$ 在 `unsigned short` 范围之内，考虑每次操作把原先的 `unsigned short` 强转成 `unsigned __int128` 后进行操作，这样可将常数除以 $8$。

但是中间的数加出来后可能超过 `unsigned short` 范围，每 $60$ 次再给每个数按位与 $1023$ 即可。

代码：

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int unsigned int
constexpr int N=1.1e5+5;int n,m,q;unsigned short a[N];
signed main(){
	ios::sync_with_stdio(false);cin.tie(0);cout.tie(0);
	cin>>n>>m>>q;for(int i=1;i<=n;++i)cin>>a[i];
	for(int o=1,op,l,r,x;o<=q;++o){
		cin>>op>>l>>r;
		if(op==1){
			cin>>x;unsigned __int128 c=x;c=c|(c<<16),c=c|(c<<32),c=c|(c<<64);
			const unsigned __int128 t=c;
			unsigned __int128*a2=(unsigned __int128*)(a+l);
			const int len=(r-l+1)>>3;
			for(int i=0;i<len;++i)a2[i]+=t;
			for(int i=l+(len<<3);i<=r;++i)a[i]+=x;
		}else{
			unsigned __int128 ans=0;
			unsigned __int128*a2=(unsigned __int128*)(a+l);
			const int len=(r-l+1)>>3;
			for(int i=0;i<len;++i)ans^=a2[i];
			for(int i=l+(len<<3);i<=r;++i)ans^=a[i];
			int res=ans^(ans>>16)^(ans>>32)^(ans>>48)^(ans>>64)^(ans>>80)^(ans>>96)^(ans>>112);
			cout<<(res&((1<<m)-1))<<'\n';
		}if(o%60==0){x=1023,l=1,r=n;
			unsigned __int128 c=x;c=c|(c<<16),c=c|(c<<32),c=c|(c<<64);
			const unsigned __int128 t=c;
			unsigned __int128*a2=(unsigned __int128*)(a+l);
			const int len=(r-l+1)>>3;
			for(int i=0;i<len;++i)a2[i]&=t;
			for(int i=l+(len<<3);i<=r;++i)a[i]&=x;
		}
	}
	return 0;
}
```
