发现一个神秘的做法。

首先可以仿照 $\text{P12200}$ 的做法做，然后检查得到的串是否字符都在 `a` 和 `z` 之间。但是这样复杂度大概是 $O(2^{|s|}\sqrt{mod})$，肯定过不去。我们发现可以只管前面几个字符，后面直接输出原串，为了方便直接管前面 $7$ 个即可，如果取更小一点可能出现找不到答案，大一点可能超时。

```cpp
#include<bits/stdc++.h>
using namespace std;
long long n,m,hs,ch;string t,s,s1,s2;unordered_map<long long,string> v;
int main(){
    srand(time(0)*time(0));
	cin>>n>>m>>s;
	v.clear();
	while(1){
		t.clear();hs=0;
		for(int j=0;j<7;j++){
			t+=char(rand()%26+'a');hs=(hs*n+t[j]-'a'+1)%m;
		}
		if(v.find(hs)!=v.end()){
            s1=v[hs];s2.clear();ch=0;
            if(s1==t){
                continue;
            }
            for(int j=0;j<7;j++){
                if(s[j]-s1[j]+t[j]>='a'&&s[j]-s1[j]+t[j]<='z'){
                    s2+=char(s[j]-s1[j]+t[j]);
	            }else{
    	            ch=1;break;
        	    }
            }
	        if(ch==0){
        	    cout<<s2;break;
    	    }
		}else{
			v[hs]=t;
		}
    }
    for(int j=7;j<s.size();j++){
        cout<<s[j];
    }
}
```
