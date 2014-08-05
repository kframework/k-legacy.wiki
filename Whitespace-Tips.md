Repeated here are the whitespace guidelines from the coding standards

* no tab characters in .k files
* no trailing whitespace at end of line
* no Windows or Mac OS 9 line breaks

Some collected tips on avoiding and correcting bad whitespace:

* IntelliJ has an option to remove trailing ws on _changed lines_ on
save. This is super useful.
* If you add ?w=1 to Github URL of diff page, it shows diffs ignoring
whitespace changes. Just like `git diff -w`.
* This vim key mapping makes `\W` delete trailing whitespace

        noremap <leader>W :%s/\s\+$//<cr>:let @/=''<CR>

* Adding this to .vimrc will highlight all tabs and trailing whitespace in red.  Very handy.

        set hlsearch
        
        highlight ExtraWhitespace ctermbg=red guibg=darkgreen
        match ExtraWhitespace /\s\+$\|\t/

We should only have correctly formatted code now, but here are some tips on merging the big whitespace-fixing commit into an unfixed branch:

* merge or rebase into your branch with the `-Xignore-space-change` flag to avoid conflicts
* The script `src/main/scripts/fix_whitespace` adjusts whitespace to obey the new guidelines (fixes Windows newlines, but not early Mac ones).
* Use `git diff --ignore-space-change` to ensure that you don't see any files that were modified which should not have been.