写得很舒服的题！

考虑 $\max(H_i,H_j,H_k)$ 显然是唯一的，它就等于 $k-i$。不妨枚举最大值的位置。

当最大值位于 $i,k$ 时，我们可以直接解出另一个位置，然后问题归于平凡。

当最大值位于 $j$ 时，我们进一步讨论 $H_i$ 和 $H_k$ 的情况：

当 $H_i=j-i,H_k=k-j$ 时，我们有 $j=i+H_i=k-H_k$。考虑到每个 $j$ 我们只会枚举一次，所以我们可以枚举 $i+H_i=j$ 的位置 $i$，这显然是均摊的。得到 $i$ 之后，根据 $H_j=k-i$ 我们可以得到 $k$，之后的问题是平凡的。

当 $H_i=k-j,H_k=j-i$ 时，我们依然有 $i+H_i=k-H_k=C$，但是 $C$ 不再是 $j$ 而是一个未知的常数。考虑到不同的 $C$ 之间显然是独立的，我们可以尝试枚举 $C$ 倒回来计算贡献。

对于存在 $\le \sqrt{2n}$ 个 $x$ 使得 $x+H_x=C$ 或者 $x-H_x=C$ 的 $C$，根据经典结论我们知道我们可以直接在里面应用平方算法枚举 $i,k$。之后可以解出 $j$，问题归于平凡。

对于大于根号的部分，显然这部分只有根号个 $C$。我们考虑对于每个 $j$ 来枚举 $C$，由于 $k-H_i=j,i+H_i=C$，我们可以得到 $k+i=j+C$，而 $k-i=H_j$，所以也能解出 $i,k$，问题归于平凡。

注意 $H_i=H_k=k-j=j-i$ 会算重，我们钦定在第二部分算到即可。

```cpp
const int N=2e5+10;
int n;
int H[N];
vector <int> p[N];
vector <pii> C[N<<2];
vector <int> big;
ll count_triples(vector<int> a){
	n=a.size();
	fr1(i,1,n) H[i]=a[i-1];
	ll ans=0;
	fr1(i,1,n){//H[i] is the max
		int k=i+H[i];
		if(k<=n&&H[k]<H[i]){
			{
				int j=i+H[k];
				if(i<j&&j<k&&k-j==H[j]) ans++;
			}
			if(i+H[k]!=k-H[k]){
				int j=k-H[k];
				if(i<j&&j<k&&j-i==H[j]) ans++;
			}
		}
	}
	fr1(k,1,n){//H[k] is the max
		int i=k-H[k];
		if(i>=1&&H[k]>H[i]){
			{
				int j=i+H[i];
				if(i<j&&j<k&&k-j==H[j]) ans++;
			}
			if(i+H[i]!=k-H[i]){
				int j=k-H[i];
				if(i<j&&j<k&&j-i==H[j]) ans++;
			}
		}
	}
	fr1(i,1,n){
		if(1<=i+H[i]&&i+H[i]<=n) p[i+H[i]].pb(i);
	}
	fr1(j,1,n){//H[j] is the max
		for(auto i:p[j]){
			int k=i+H[j];
			if(i<j&&j<k&&k<=n&&H[k]==k-j){
				ans+=(H[k]!=H[i]);
			}
		}
	}
	fr1(i,1,n){
		C[i+H[i]+n].pb(mp(i,1));
		C[i-H[i]+n].pb(mp(i,0));
	}
	int lim=sqrtl(2*n);
	fr1(c,0,3*n){
		if(C[c].size()<=lim){
			for(auto I:C[c]){
				if(!I.se) continue;
				int i=I.fi;
				for(auto K:C[c]){
					if(K.se) continue;
					int k=K.fi;
					int j=k-H[i];
					if(i<j&&j<k){
						ans+=(H[j]==k-i);
					}
				}
			}
		}
		else big.pb(c-n);
	}
	fr1(j,1,n){
		for(auto C:big){
			if((j+C+H[j])%2!=0) continue;
			int k=(j+C+H[j])/2;
			int i=k-H[j];
			if(i<j&&j<k&&i>=1&&k<=n){
				ans+=(H[j]==k-i&&H[k]==j-i&&H[i]==k-j);
			}
		}
	}
	return ans;
}
//ALL FOR Zhang Junhao.
```
