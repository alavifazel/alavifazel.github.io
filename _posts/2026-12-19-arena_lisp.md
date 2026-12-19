---
layout: post
title: "arena-lisp: A tiny Lisp interpreter"
permalink: arena-lisp
description: arena-lisp, A tiny lisp interpreter.
date: 2026-12-19 05:19:46 +0330
categories: ee
---

A few years ago, when I first started working with microcontrollers (MCUs), I had an idea: instead of writing the firmware entirely in C or C++, we could write a set of primitive C/C++ functions first, then express the application logic in the Lisp language using those functions, and lastly, include a tiny Lisp interpreter to run it. Because the application logic is executed by the Lisp interpreter, we could run different test codes on the board without recompiling or reflashing.

If you are not familiar with Lisp, it's a language consisting of what's called "s-expressions" with the form `(operator operand1 operand2 ...)`. For instance, to add two numbers, we write:

(+ 1 2)

and you can nest these expressions to make more complicated programs. The benefit? The grammar is extremely simple, and the code written in Lisp can be parsed easily with something like the "recursive descent" technique. That is a suitable attribute for MCUs.

Lisp is nowadays used extensively in the GNU ecosystem, for example for configuring Emacs and Guix, as well as an intermediate language in the GCC compiler (its RTL is s-expression based). 

Recently I had time to revisit the idea. After a little searching, I came across uLisp for microcontrollers. It supports defining custom functions, but it's closer to a full Lisp interpreter meant for writing all the firmware in Lisp. I wanted a more minimal Lisp interpreter, with only the absolute essentials, plus support for custom functions so we can define 'adc_read' and so on. I also wanted it in modern C++ (C++17 or newer). Lastly, it was just fun to write a Lisp interpreter from scratch. Hence, I made this project and called it "arena-lisp". The repo is hosted at:

[https://github.com/arena-lisp/arena-lisp](https://github.com/arena-lisp/arena-lisp)

It's a tiny Lisp interpreter, and for the Lisp code you can interpret with it, you can refer to the README file in the repo. Any feedback on this pet project would be appreciated.