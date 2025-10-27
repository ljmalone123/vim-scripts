There are 2 python scripts for formatting Verilog code.
    1) align_paren.py
    2) yank.py

align_paren.py aligns the left and right parantheses in a module instatiation
yank.py        takes a module declaration and converts it to a module instantiation

In you vimrc file

nnoremap ,a :py3file align_paren.py<CR>

nnoremap ,y :py3file yank.py<CR>

nnoremap ,p :put =get(g:,'verilog_instance')<CR>


