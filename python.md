# python

## python 가상환경 (for Mac)

### homebrew 설치
- 터미널에서 실행 [참고](http://brew.sh/index_ko.html)
```
# user$는 사용자명, 터미널에 입력하지 않음.
user$ ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```

### pyenv 설치
- [dobest.io - 참고](https://dobest.io/how-to-set-python-dev-env/) 
```
user$ brew update  
user$ brew install pyenv  
```

### 환경변수 설정
- 환경변수 추가, 이후 터미널 재시작
```
user$ echo 'eval "$(pyenv init -)"' >> ~/.bash_profile 
```

### python 3.x.x 설치
- 설치가능 버전 확인
```
user$ pyenv install -list
```

- 3.4.3 설치시
```
user$ pyenv install -v 3.4.3
```
- 만약 설치가 안된다면...1
   - 특히, Error: ... Missing the OpenSSL lib? [참고](https://github.com/yyuu/pyenv/issues/22)
      - 환경설정 추가
```
user$ echo 'export CPPFLAGS="-I$(brew --prefix openssl)/include"' >> ~/.bash_profile 
user$ echo 'export LDFLAGS="-L$(brew --prefix openssl)/lib"' >> ~/.bash_profile 
```
- 만약 설치가 안된다면...2
   - Error: ... Build faild for ssl error of curl [참고](https://github.com/yyuu/pyenv/issues/2)
      - 해결방법
```
xcode-select --install

user$ echo 'export EZ_SETUP_OPTS="--insecure"' >> ~/.bash_profile
```

### virtualenv 설치

- 설치
```
user$ brew install pyenv-virtualenv  
```

- 환경변수 추가
```
user$ echo 'eval "$(pyenv virtualenv-init -)"' >> ~/.bash_profile 
```

### virtualenv 사용법
- 가상환경 만들기
```
# pyenv virtualenv [PYTHON_VERSION] [VIRTUAL_ENV_NAME]
user$ pyenv virtualenv 3.4.3 venv-3.4.3
```
- 가상환경 활성화
```
user$ pyenv activate venv-3.4.3

#확인
user$ python --version
```
- 가상환경 비활성화
```
user$ pyenv deactivate venv-3.4.3

#확인
user$ python --version
```

## with pydev
### python interpreter 설정

- [참고](http://ntraft.com/eclipse-with-pydev-and-virtualenv/)
