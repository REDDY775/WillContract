# WillContract

// SPDX-License-Identifier: MIT
pragma solidity ^0.8.0;

contract WillContracts {
    uint startTime ;
    uint tenYears;
    uint public lastVisited;
    address owner;
    address payable  recipient;

    constructor(address payable  _recipient) {
        tenYears = 1 hours * 24 * 365 * 10;
        startTime = block.timestamp;
        lastVisited = block.timestamp;
        owner = msg.sender;
        recipient = _recipient;
    }

    modifier onlyRecipient() {
        require(msg.sender == recipient);
        _;
    }

    modifier onlyOwner() {
        require(msg.sender == owner);
        _;
    }

    function deposit() public payable onlyOwner {
        lastVisited = block.timestamp; 
    }

    function ping() public onlyOwner {
        lastVisited = block.timestamp;  
    }

    function clim() external onlyRecipient {
        require(lastVisited < block.timestamp - tenYears);
        payable(recipient).transfer(address(this).balance);
    }
}
