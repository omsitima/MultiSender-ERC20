# MultiSender-ERC20
MultiSender ERC20
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import "@openzeppelin/contracts/token/ERC20/IERC20.sol";

contract MultiSenderERC20 {
    function send(address token, address[] memory users, uint256 amount) public {
        for (uint256 i = 0; i < users.length; i++) {
            IERC20(token).transferFrom(msg.sender, users[i], amount);
        }
    }
}
